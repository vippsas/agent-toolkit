---
name: psp
description: >-
  Integrate Vipps MobilePay payments and subscriptions as a Payment Service Provider (PSP) doing card passthrough.
  Use when the user mentions PSP, payment service provider, card passthrough, CARD_PASSTHROUGH, cardPassthrough,
  Psp-Id, cardCallbackUrl, callbackUrl, psp-epayment-api, psp-recurring-api, or acting on behalf of a merchant's
  sales unit.
---

# PSP card passthrough

For PSPs who acquire cards themselves and settle with the merchant directly, instead of a merchant taking
payments through their own Vipps MobilePay agreement.

This skill is additive. Read `../epayment/SKILL.md` first for one-time payments or `../recurring/SKILL.md` for
subscriptions: payment/agreement/charge creation, states, capture, refund, and errors are the same for a PSP and
are not repeated here. This page covers only what changes when a PSP does card passthrough.

## What changes for a PSP

Vipps MobilePay hands the customer's card data to the PSP instead of authorizing the card itself. The customer
still picks Vipps or MobilePay and confirms in the app; the PSP then processes the card with its own acquirer and
tells Vipps MobilePay the outcome. Settlement is between the PSP and the merchant, not through Vipps MobilePay.

## Credentials and headers

- PSP keys are their own credential set, not interchangeable with regular merchant or partner keys. Get them
  from your PSP Partner Manager, who also issues your `Psp-Id`.
- Send `Psp-Id` on every ePayment, Recurring, and webhook request, in addition to the usual headers from
  `../best-practices/SKILL.md`. It does not go on the `POST /accesstoken/get` call itself — only `client_id`,
  `client_secret`, and `Ocp-Apim-Subscription-Key` do. Both APIs enforce it: a missing header is `401 Unauthorized`,
  and a `Psp-Id` that does not match the PSP the `Merchant-Serial-Number` belongs to is `403 Forbidden`.
- `Merchant-Serial-Number` is the *merchant's* MSN, the sales unit being acted on behalf of, never the PSP's own.
  This is the easiest header to get wrong.
- Each merchant's MSN comes from the PSP Merchant API, which creates, updates, and deactivates the merchants you
  process for. See `references/merchant-api.md`.

## ePayment PSP: create a payment

Same `POST /epayment/v1/payments` as a direct integration, with `Psp-Id` added and
`paymentMethod.type: CARD_PASSTHROUGH` plus a required `psp` object:

```json
{
  "amount": { "currency": "NOK", "value": 6000 },
  "customer": { "phoneNumber": "4712345678" },
  "paymentMethod": { "type": "CARD_PASSTHROUGH" },
  "psp": {
    "pspReference": "payment-ref-123456",
    "callbackUrl": "https://example.com/psp-callback",
    "allowedCardTypes": ["VISA_DEBIT", "VISA_CREDIT", "ELEC_DEBIT", "DANKORT", "MC_CREDIT", "MC_DEBIT"],
    "publicEncryptionKeyId": "3f1c2e90-7a4b-4c9d-8f21-6b3e2d7a91c4"
  },
  "reference": "acme-shop-123-order123abc",
  "userFlow": "WEB_REDIRECT",
  "returnUrl": "https://example.com/redirect?orderId=1512202",
  "paymentDescription": "Purchase of socks"
}
```

`psp` fields:

| Field | Required | Notes |
| ----- | -------- | ----- |
| `pspReference` | Yes | Your own reference for this payment |
| `callbackUrl` | Yes | Where the card token or encrypted PAN is sent. See Card callback below |
| `allowedCardTypes` | Yes | `VISA_DEBIT`, `VISA_CREDIT`, `ELEC_DEBIT`, `MC_CREDIT`, `MC_DEBIT`, `DANKORT` |
| `preferVisaPartOfVisaDankort` | No | Route a co-branded Visa/Dankort card through Visa. Default `false` |
| `publicEncryptionKeyId` | No | GUID of your registered public key. Without it, standalone Dankort cards fail |

PSPs are not currency-restricted to the sales unit's registered market: `NOK`, `DKK`, `EUR`, `SEK`, `USD`, `GBP`
are all allowed, cross-border, as long as the commercial agreement covers them.

Every `userFlow` works with card passthrough. In person (`PUSH_MESSAGE` with `customer.phoneNumber`) and with a QR on
a screen (`QR`), also send `"customerInteraction": "CUSTOMER_PRESENT"`, which regulation requires. `receipt` is not
used by PSP integrations. Error 4160 means the payment method type is invalid for `CARD_PASSTHROUGH`.

After the card callback, use the normal ePayment capture, refund, and cancel calls (`../epayment/SKILL.md`,
`Psp-Id` header added) to keep Vipps MobilePay's view of the payment in sync. **These calls move no money.** Capture,
refund, and cancel happen in your own systems first; then call the endpoint so the app shows the customer the right
status.

### Express for PSPs

Same as direct Express (`../epayment/references/features.md`), delivered through card passthrough: add
`profile.scope` (must include `address`, plus every other scope needed to deliver the order, usually
`name email phoneNumber address`) and `shipping` to the `CARD_PASSTHROUGH` create request above.
The merchant's sales unit must be approved for Express first. Retrieve `shippingDetails` and `userDetails` from
`GET /epayment/v1/payments/{reference}` (with `Psp-Id`) or the webhook, same shape as direct Express.
The `amount` in the card callback includes the shipping cost the customer selected. Authorize that amount.

## Recurring PSP: agreement sign-up

Same `POST /recurring/v3/agreements` as a direct integration, with the merchant's `Merchant-Serial-Number` and a
`psp` object added:

```json
{
  "pricing": { "type": "LEGACY", "currency": "NOK", "amount": 10000 },
  "interval": { "unit": "MONTH", "count": 1 },
  "initialCharge": { "amount": 10000, "description": "First payment", "transactionType": "RESERVE_CAPTURE" },
  "merchantRedirectUrl": "https://example.com/redirect",
  "merchantAgreementUrl": "https://example.com/agreement",
  "productName": "Streaming subscription",
  "psp": {
    "pspReference": "subscription-product-123",
    "callbackUrl": "https://example.com/psp-callback",
    "allowedCardTypes": ["VISA_DEBIT", "VISA_CREDIT", "ELEC_DEBIT", "MC_CREDIT", "MC_DEBIT", "DANKORT"],
    "preferVisaPartOfVisaDankort": true
  }
}
```

Same fields as the ePayment `psp` object. In the agreement,
`pspReference` must match `^[a-zA-Z0-9_-]{1,64}$`, otherwise the request is rejected with
`400 Bad Request`. The agreement sign-up is a Customer-Initiated Transaction (CIT) the PSP itself processes through the card callback, to verify
the payment source and confirm the agreement — Vipps MobilePay does not do this for you. `initialCharge` sets
the CIT amount; omit it and a zero-amount verification runs instead. `initialCharge.description` is optional; if
omitted, it falls back to the agreement's `productName`.

A user changing their card on an existing agreement triggers the same card callback with a zero-amount CIT.
Nothing to build beyond handling that callback.

`callbackUrl` must be HTTPS; deeplinks are not allowed. The `psp` object can be changed later with
`PATCH /recurring/v3/agreements/{agreementId}`: fields you include replace the old values, and omitted ones stay.

PSPs can call only these Recurring endpoints: draft, update, list, and get agreements; get and list charges; the
three v4 charge endpoints below; and v3 capture, refund, and cancel. Anything else is not available to PSPs.

Stopping a PSP agreement (`PATCH` with `{"status": "STOPPED"}`) cancels only `PENDING` and `DUE` charges. `RESERVED`
and `PARTIALLY_CAPTURED` charges, including the initial charge, are kept so you can still capture them. Cancel
the ones you will not capture.

### Recurring PSP: charges

Charges are PSP-initiated, batched, and use dedicated v4 endpoints, not the v3 ones in `../recurring/SKILL.md` —
the v3 charge creation endpoints reject PSP requests with `403 Forbidden`, and the v4 endpoints return `403 Forbidden`
with the `invalid-sale-unit` problem type to merchants that are not PSPs:

| Step | Call |
| ---- | ---- |
| Create a batch (1–50 charges) | `POST /recurring/v4/agreements/charges` |
| Get card data for a due `RECURRING` charge | `GET /recurring/v4/agreements/{agreementId}/charges/{chargeId}/payment-info` |
| Report the outcome | `POST /recurring/v4/agreements/{agreementId}/charges/{chargeId}/result` |

The batch request is a plain array of charge items (same `type`, `amount`, `description`, `chargeId`,
`agreementId`, `transactionType` fields as `../recurring/references/charges.md`, plus `due` and `retryDays` for
`RECURRING` items). An optional `externalId` (`^[a-zA-Z0-9_-]{1,64}$`, not unique, not used for idempotency)
maps a charge to an ID in your system; a bad format is rejected in `failedCharges` with
`external_id_invalid_format`. `description` is optional here; if omitted, the charge description falls back to the
agreement's `productName`. The response splits into `successfulCharges`, `failedCharges`, and `retryableCharges`;
retry only the last one, with the same `agreementId` and `chargeId`. Item order in the response is not guaranteed, so
match items on `agreementId` plus `chargeId`, never by position. Each item has an error `code`; branch on `code`, not
on the description, and expect new codes:

- `retryableCharges`: `processing_timeout` (outcome uncertain) and `technical_error`. Retry with the same IDs.
- `failedCharges`: fix the request before trying again. For example `due_date_too_soon`, `amount_too_high`,
  `agreement_not_active`, `agreement_not_psp`, `retry_days_not_allowed` (on `UNSCHEDULED`), `charge_already_exists`,
  or `charge_in_invalid_state` (create a new charge with a different `chargeId`). A charge is also failed when the
  card has neither a network token nor, with `publicEncryptionKeyId` on the agreement, an encrypted PAN.

Card data delivery differs by charge type:

- **`UNSCHEDULED`**: `cardInfo` comes back directly in `successfulCharges` at creation. No `payment-info` call.
- **`RECURRING`**: created `DUE` with no card data. Call `payment-info` on or after the `due` date to fetch it,
  before reporting a result — reporting first returns `409 Conflict`.

Process the payment yourself with the returned `networkToken` or `encryptedPan`, using `cardInfo.citReference`
(`networkTransactionReference`, and `transactionLinkId` for Mastercard, both the values you returned in the card
callback when the card was added to the agreement) to mark it as a merchant-initiated transaction (MIT) linked to
the agreement's customer-initiated transaction (CIT). Then always report the result:

```json
{ "status": "SUCCESS" }
```

or

```json
{ "status": "FAILED", "error": { "code": 300, "retry": true, "message": "Refused by Issuer" } }
```

`error.retry: true` keeps the charge `DUE` and retryable until the end of `due` + `retryDays` days (agreement local
time): for `RECURRING`, `retryDays` (`0`-`14`, default `14`) extends the window past the `due` you chose; for
`UNSCHEDULED`, `due` is set to the creation date and `retryDays` must be `0` or omitted, so the window closes at
the end of that same day. `retry: false` settles it to `FAILED`. `payment-info` keeps returning card data throughout
the window, so fetch it again before each retry. When the window closes, report a final result: `SUCCESS`, or
`FAILED` with `retry: false`. `error.retry` is required; `error.message` is optional, kept for auditing, and never shown
to the payer.

`error.code` uses the card callback codes and sets the charge's `failureReason`, which tells the user in the app what
to fix:

| `error.code` | `failureReason` |
| ------------ | --------------- |
| `100`, `200`, `400` | `user_action_required` |
| `210`, `300`, `500` | `non_technical_error` |
| `600`, `700`, `900` | `technical_error` |

Reporting `SUCCESS` with `transactionType: RESERVE_CAPTURE` reserves the charge for a later `POST .../capture`, full
or partial; `DIRECT_CAPTURE` captures it in full immediately, with no partial capture possible. Skipping the result
report leaves the charge stuck and the customer sees it as unresolved in the app.

Everything after a successful charge — capture, refund, cancel — uses the same v3 endpoints as
`../recurring/SKILL.md`.

## Card callback

Shared by ePayment PSP (payment creation) and Recurring PSP (agreement sign-up, payment source updates). Vipps
MobilePay `POST`s to your callback URL (`psp.callbackUrl`) synchronously; you must respond within 20 seconds or the operation
fails and cannot be retried by the user.

A `FAIL` with a retryable `errorCode` lets the user try again with the same or another card. A timeout or HTTP 500
cannot be retried by the user; a new payment is needed.

Request carries `pspReference`, `authorizationAttemptId`, `merchantSerialNumber`, `amount`, and `cardInfo`
(`maskedCardNumber`, `cardType`, `cardIssuedInCountryCode`, `cardDataType: TOKEN | PAN`, and either `networkToken`
or `encryptedPan`). Field details, the `errorCode` table, and encrypted PAN setup are in
`references/card-callback.md`. Verify it with HMAC-SHA256 over `x-ms-date`, `Host`, and `x-ms-content-sha256`, signed with
your PSP client secret — same scheme as `../webhooks/SKILL.md`, but signed with your client secret instead of a
webhook `secret`.

Respond with:

```json
{ "status": "RESERVE", "networkTransactionReference": "123456789" }
```

or `{ "status": "FAIL", "errorCode": 300, "errorMessage": "Refused by Issuer" }`, or `{ "status": "SOFT_DECLINE",
"softDeclineUrl": "https://example.com" }` when the issuer needs a 3-D Secure step-up. Always respond `HTTP 200 OK`;
`errorCode` and `errorMessage` are required with `FAIL`.

`networkTransactionReference` is optional on `RESERVE`: include it when you have one. For ePayment, it is passed on
to the merchant in `GET /epayment/v1/payments/{reference}` and the `epayments.payment.authorized.v1` webhook.

For Recurring PSP callbacks on Mastercard cards, also include the Mastercard Transaction Link ID as
`transactionLinkId` in the `RESERVE` response.

On `SOFT_DECLINE`: host the 3-D Secure session yourself, redirect the user to
`softDeclineCompletedRedirectUrl` from the original callback, unchanged, once it completes. Don't redirect to the
merchant's `returnUrl` or anywhere else: that page opens in the app's web view, no second callback is sent, and the
payment can stay `CREATED`. Then expect a **second** card
callback with the same `authorizationAttemptId` and a fresh cryptogram. Respond to that one with `RESERVE` or
`FAIL` to finish.

Always process the card using the `cardType` from the callback (`VISA_DEBIT`, `VISA_CREDIT`, `ELEC_DEBIT`, `MC_DEBIT`,
`MC_CREDIT`, or `DANKORT`, the same underscore values as `allowedCardTypes`), rather than assuming it from
`allowedCardTypes` — this
matters for co-branded Visa/Dankort cards and PSD2 strong customer authentication.

## Webhooks

PSPs need webhooks the same way a direct merchant does, plus the partner/PSP-wide registration that covers every
sales unit at once. See `../webhooks/SKILL.md` for both.

For ePayment, subscribe to `authorized`, `aborted`, `expired`, and `terminated`, not only `authorized`: an unattended
screen otherwise keeps showing a payment that can no longer be completed. A PSP-wide registration delivers every
merchant's events to one URL, so route on `msn` and `reference` in the payload.

## Testing

Cards can't be added in the test app. Whatever card the user picks, the card callback in test carries a test token,
a Visa token by default. Specific payment amounts select other tokens, for example `3100` emulates a card that is
not eligible. The table is in `references/card-callback.md`. For encrypted PAN in test (amounts `5400` and `3100`), see the same file.

## Go live

Finish testing, then email the filled-in PSP checklist to developer@vippsmobilepay.com, with request examples no more
than 1 month old, a video of the payment flow, and a short description of the solution. Integrate all endpoints
listed in the checklist. Requirements that are easy to miss:

- Onboard every merchant as an individual merchant, never a super merchant, with a valid `mccCode` and the merchant's
  own name and logo (see `references/merchant-api.md`).
- Update Vipps MobilePay with capture or cancel for every payment or charge, and with refund when you refund.
- Send `"customerInteraction": "CUSTOMER_PRESENT"` for in-store payments.
- Handle `returnUrl` opening in the phone's default browser, and never rely on the redirect alone.

After approval you get production access. ePayment PSP: complete production transactions, preferably with a pilot
merchant, and send a `reference` for each of: a card callback answered with `RESERVE`, with `FAIL`, and with
`SOFT_DECLINE`, plus a capture, a refund, and a cancel. Recurring PSP: ask your PSP Partner Manager to enable your PSP
in production once the integration is validated.

## Don't use these unless the PSP specifically asks for it

The Vipps PSP API and MobilePay Online are in maintenance mode: we continue to support and maintain them, and no end
of life date is planned, but new PSP functionality goes into ePayment PSP and Recurring PSP, so build new
integrations against those instead. This mirrors the "eCom API and Checkout API are legacy" rule for direct
merchants in `../best-practices/SKILL.md`.

## Deeper reference

- `references/card-callback.md` — callback request fields, `errorCode` table, HMAC verification, encrypted PAN setup,
  test tokens
- `references/merchant-api.md` — PSP Merchant API: create, update, list, and deactivate merchants

Canonical pages: <https://developer.vippsmobilepay.com/docs/APIs/psp-epayment-api/epayment-psp-api-guide.md>,
<https://developer.vippsmobilepay.com/docs/APIs/psp-epayment-api/epayment-psp-checklist.md>,
<https://developer.vippsmobilepay.com/docs/APIs/psp-recurring-api/recurring-psp-api-guide.md>,
<https://developer.vippsmobilepay.com/docs/APIs/psp-recurring-api/recurring-psp-api-checklist.md>,
<https://developer.vippsmobilepay.com/docs/APIs/psp-merchant-api/psp-merchant-api-guide.md>.

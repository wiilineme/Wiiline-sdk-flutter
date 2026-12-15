# Changelog

## 0.6.1

- README and homepage links now point to `https://connect.wiiline.me`.

## 0.6.0

- Default `baseUrl` is now `https://connect.wiiline.me` (was `https://wiiesim.me`).
  The old address keeps working, so older versions need no change. If you set
  `baseUrl` yourself, nothing changes for you.

## 0.3.2

- `Plan.ekyc` (new `PlanEkyc`): identity verification (eKYC / real-name
  registration) required by the plan - `required`, `beforeUse`, `countries`, `link`,
  `note`. `required` is false when the plan needs none (also when the API does not
  send the field). Show `note` and `link` to the customer before purchase.

## 0.3.1

- `esim.issue(idempotencyKey: ...)` is optional again (the API no longer requires
  the header). Sending one is still recommended for safe retries.

## 0.3.0

- Breaking: `esim.issue()` now requires `idempotencyKey` (sent as the
  `Idempotency-Key` header). Use one unique key per purchase and reuse it when
  retrying, so a purchase is never charged twice; if `order.isPending`, check the
  order with `esim.getOrder()` before buying again.

- `TopupPackage`: new `planPrice`, `serviceFee`, `planType`, `countriesIncluded`.
  `price` is the full amount charged when the package is applied.
- `esim.checkTopup()` now lists upgrade/downgrade options for more eSIMs.

## 0.2.0

- Added `esim.change(iccid)` - replace an eSIM with a new one (new ICCID and QR
  code); returns `ChangeResult`. Limited to 3 replacements per account.
- Added the `esim.replaced` webhook event (`WebhookEventTypes.esimReplaced`).
- Breaking: removed `Plan.provider`, `EsimRecord.providerStatus`,
  `IssueResult.provider` and `TopupCheckResult.provider` - the API no longer
  says which network supplier fulfils a plan or an eSIM.

## 0.1.0

- Initial release.
- `WiilineClient` with API-key (server) and backend-proxy (Flutter app) modes.
- Plans: `plans.list()`, `plans.get()`.
- eSIMs: `issue()`, `info()`, `checkTopup()`, `renew()`, `listTopups()`,
  `upgrade()`, `getOrder()`.
- Typed models (`Plan`, `EsimRecord`, `Transaction`, results) with UTC dates,
  `EsimStatus` and `ActivationType` enums, device fields, and `raw` access.
- `WiilineApiException` with `code`, `status`, `retryAfter`.
- Webhooks: `verifyWebhookSignature()`, `constructWebhookEvent()` and
  `WebhookEventTypes`, for the unified `{ order, esim, change }` payload.

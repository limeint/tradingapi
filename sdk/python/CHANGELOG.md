# Changelog

All notable changes to the Limeint Trade API Python SDK are documented in this
file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The PyPI distribution is `limeint-sdk`; the Python import name is
`trade_api`.

## [Unreleased]

## [2.26.1] — 2026-12-22

The Python and Node.js SDKs are released together as `2.26.1`. Only protobuf
documentation changed since `2.26.0`; there are no schema or wire changes.

### Changed

- The `orders_service.proto` documentation now describes multi-leg orders
  (`ORDER_TYPE_MULTI_LEG`): the meaning of `symbol`, `quantity`, `limit_price`
  and `legs`, how leg ratios are reduced, and how responses report quantities.
  The `PlaceOrder` request example is corrected and extended with a multi-leg
  body.

## [2.26.0] — 2026-12-14

Protobuf contracts are re-synced with the Trade API `2.26.0` release line.

### Added

- `Quote.ask_time` and `Quote.bid_time` report when the best ask and best bid
  price were last updated. They are set only while there is an active ask or
  bid. Both fields are also described in the AsyncAPI specification.

### Changed

- The `GetAssetResponse.price_cost` documentation now defines it as the
  monetary change in the value of one instrument unit per 1.0 increase of the
  quote, in the settlement currency of the trading mode.

## [2.25.0] — 2026-12-01

Protobuf contracts are re-synced with the Trade API `2.25.0` release line.

### Added

- `GetAssetResponse.price_cost` converts a quoted price into the monetary value
  of one instrument unit (one contract for derivatives) in `quote_currency`.
  Multiply the price step by `price_cost` to get its monetary value.

## [2.24.0] — 2026-11-16

Protobuf contracts are re-synced with the Trade API `2.24.0` release line.

### Added

- `GetAssetResponse.price_step` (`GetAssetResponse.PriceStep`) describes a
  price step that depends on the order price. It is set when `min_step = 0`:
  `step` applies below `threshold_price`, and `step_from_threshold` applies at
  or above it.

## [2.23.0] — 2026-10-09

Protobuf contracts are re-synced with the Trade API `2.23.0` release line.

### Added

- `Position.current_price_currency` and `Position.average_price_currency`.
- `Transaction.symbols`, the full list of tickers in a transaction. `symbol`
  is kept and holds the first element.
- `AccountTrade.commission` (`AccountTrade.Commission` with `value` and
  `currency`), filled in for historical trades.
- `OrderState.status_description`.
- SL/TP volume in percent of the position: `SLTPOrder.sl_qty_measure` and
  `SLTPOrder.tp_qty_measure` take the new `SLTPQtyMeasure` enum.
- `SLTPOrder.sl_guard_time` and `SLTPOrder.tp_guard_time`, in seconds.

### Removed

- The `FORTS` portfolio message and `GetAccountResponse.portfolio_forts`,
  which belong to the Moscow Exchange derivatives market and are not part of
  this API's contracts. `trade_api.accounts.FORTS` is gone in Python and the
  `FORTS` export is gone in Node.js.

## [2.19.1] — 2026-08-20

### Fixed

- `AuthService` is now reached without an `Authorization` header in both SDKs.
  `TokenDetails` carries its token in the request body, and the server rejects
  the call with `INVALID_ARGUMENT` ("Token is invalid or malformed") when a
  header is also present. This made `client.auth.TokenDetails` (Python) and
  `api.auth.tokenDetails` (Node.js) fail for every caller, including the
  authentication examples, which use it to discover account IDs. The public
  auth stub now sits on the credential-free channel that already served `Auth`
  and `SubscribeJwtRenewal`. Every other service is unchanged and still sends
  the header.

### Changed

- The asynchronous Python auth channel now carries the retry interceptors, so a
  transient `UNAVAILABLE` on the initial `Auth` call is retried instead of
  surfacing immediately. Streaming RPCs, including `SubscribeJwtRenewal`, are
  unaffected — the stream interceptor is a pass-through.

## [2.19.0] — 2026-08-18

Protobuf contracts are re-synced with the Trade API `2.19.0` release line.

### Removed

- `ReportsService` and its `CreateAccountReport`, `GetAccountReportInfo`, and
  `SubscribeAccountReportInfo` RPCs, dropped from the `2.19.0` contracts. The
  `client.reports` sub-client and the `trade_api.reports` message module are
  gone in Python; the `reports` client property and the `@limeint/trade-api/reports`
  subpath export are gone in Node.js. Callers that generated account reports
  must migrate off these RPCs.

## [2.18.2] — 2026-08-13

First stable release of the shared Python and Node.js version line. `2.18.1`
was tagged but never published to any registry; upgrade from `2.18.1-rc.1`
directly to this version.

### Changed

- The default endpoint is now `api.limeint.eu:443`, replacing
  `api.finam.ru:443`. Callers that relied on the old default must upgrade;
  an explicit `endpoint=` argument is unaffected.
- Protobuf contracts are re-synced with the Trade API `2.18.1` release line:
  accounts, assets, auth, corporate actions, market data, orders, usage
  metrics, `Side`, and `trade`.
- `trade_api.__version__` now reports the installed distribution version
  instead of a hardcoded literal, which had drifted to `2.18.0`.

### Removed

- `CorporateActionsService.GetFutureBondsEvents` and
  `CorporateActionsService.GetPastBondsEvents`, along with the `BondEvent`,
  `CouponEventDetails`, `AmortizationEventDetails`, `OfferEventDetails`, and
  `BondEventType` definitions added in `2.17.0`. Splits and dividends are
  unchanged.
- The `MC` account message and the `portfolio_mc` field it populated on the
  accounts response.

## [2.18.1-rc.1] — 2026-07-30

### Changed

- The supported Python floor is 3.10 because release protobuf stubs use
  protobuf 7 gencode.
- Runtime minimums now match the pinned release generators:
  `grpcio>=1.83.0` and `protobuf>=7.35.1`.
- The Python and Node.js SDKs now share one version and GitHub Release.

## [2.18.0] — 2026-07-20

### Added

- `Constituents.weight` — weight of the instrument within the index.

## [2.17.0] — 2026-06-25

### Added

- New `CorporateActionsService` proto with two RPCs: `GetFutureBondsEvents` and `GetPastBondsEvents` —
  bond event calendars (coupons, amortisations, offers) with date-range filtering, sorting, and
  pagination.
- `OrderState.triggered_order_id` — ID of the exchange order generated when a stop condition or
  stop-price is triggered.

## [2.16.0] — 2026-06-05

Version aligned with the Trade API protocol release line. No API changes since
`0.1.0`.

## [0.1.0] — 2026-05-26

Initial public release.

### Added

- `TradeAPIClient` — synchronous client with automatic JWT issuance, background
  refresh via `AuthService.SubscribeJwtRenewal`, and exponential-backoff
  retries on transient gRPC failures (`UNAVAILABLE`, `RESOURCE_EXHAUSTED`).
- `AsyncTradeAPIClient` — asyncio counterpart, mirroring the sync surface 1:1
  using `grpc.aio`. Streaming RPCs return async iterators.
- Service stubs exposed as attributes: `auth`, `accounts`, `assets`,
  `market_data`, `orders`, `reports`, `metrics`. The full proto surface is
  available without a translation layer.
- Per-service message re-export modules for short imports —
  `trade_api.accounts`, `.assets`, `.market_data`, `.orders`,
  `.reports`, `.metrics`, `.auth_messages`. `Side` is re-exported alongside
  `Order` in `trade_api.orders`.
- Typed exception hierarchy mapped from gRPC status codes
  (`AuthError`, `PermissionDeniedError`, `InvalidArgumentError`,
  `NotFoundError`, `RateLimitError`, `DeadlineExceededError`,
  `InternalError`, `ServiceUnavailableError`), with `from_rpc_error()` to
  convert raw `grpc.RpcError` to a typed `TradeAPIError`.
- `RetryPolicy` — configurable exponential backoff with jitter for unary
  RPCs. Streaming RPCs are not retried; callers handle reconnection at a
  meaningful boundary.
- Generated proto stubs ship pre-compiled in the wheel — end users never
  need protoc. Type stubs (`.pyi`) generated via `mypy-protobuf` are
  included, so RPC methods are visible to Pyright/Pylance/mypy.
- `py.typed` marker — full static-typing support.
- Examples for auth + accounts, placing/cancelling orders, and async quote
  subscription.

### Notes

- Distribution name on PyPI is `limeint-sdk`. The import name remains
  `trade_api`.

[Unreleased]: https://github.com/limeint/tradingapi/compare/2.19.1...HEAD
[2.19.1]: https://github.com/limeint/tradingapi/releases/tag/2.19.1
[2.19.0]: https://github.com/limeint/tradingapi/releases/tag/2.19.0
[2.18.2]: https://github.com/limeint/tradingapi/releases/tag/2.18.2
[2.18.1-rc.1]: https://github.com/limeint/tradingapi/releases/tag/2.18.1-rc.1
[2.18.0]: https://github.com/limeint/tradingapi/releases/tag/2.18.0
[2.17.0]: https://github.com/limeint/tradingapi/releases/tag/2.17.0
[2.16.0]: https://github.com/limeint/tradingapi/releases/tag/2.16.0
[0.1.0]: https://github.com/limeint/tradingapi/releases/tag/v0.1.0

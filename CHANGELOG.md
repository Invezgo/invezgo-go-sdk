# Changelog

All notable changes to this project are documented in this file.

## v2.6.0

### Added
- News and disclosure: optional `NewsParams.From` / `NewsParams.To` and `DisclosureParams.From` / `DisclosureParams.To` (`YYYY-MM-DD`, WIB, inclusive) to filter by date range, up to 2 years back.

### Removed
- Financial statement, financial statement chart, keystat, keystat chart and flow of funds: the `Q4` constants (`FinancialStatementTypeQ4`, `FinancialStatementChartTypeQ4`, `KeystatTypeQ4`, `KeystatChartTypeQ4`, `FlowOfFundsTypeQ4`). The API supports `FY`, `Q` and `Q1`–`Q3` only.

### Changed
- Regenerated from the latest OpenAPI spec. Documentation only:
  - Financial statement, keystat and their charts: `limit` defaults to 2 for `FY` and `Q1`–`Q3` (max 2, last 2 years); `type=Q` keeps default and max 8.
  - Running trade: `limit` allows up to 1000 rows per page (was 500); today's complete data is available from 18:00 WIB.
  - Shareholder KSEI, shareholder classification and free float: `range` is at most 24 months (was 36).
  - Price seasonality: `range` is effectively capped at 2 years.
  - News, disclosure, suspend, UMA, calendar and broker/stock summaries: data is limited to the last 2 years.
- Realtime endpoints are now marked with an OpenAPI badge instead of a `[REALTIME]` summary prefix; their cache tier is unchanged.

## v2.5.0

### Added
- Realtime `trades` channel: `RealtimeTrade.Board` (`RG` regular, `NG` negotiated, `TN` cash). Negotiated and cash trades are now streamed under the normal stock code.

### Changed
- Realtime `trades` channel: `RealtimeTrade.Side` is empty for `NG` and `TN` trades, which have no aggressor side.
- Regenerated from the latest OpenAPI spec. Documentation only, no API or signature changes:
  - Running trade, large orders, footprint, candle brokers, momentum chart, intraday inventory chart, sankey chart, price table and time table: `date` is limited to the last 3 months; older dates are rejected with 422.
  - Multi timeframe chart: stocks only (index codes are no longer documented); history limits are now `1` = 1 month, `5` = 2 months, `15` = 4 months, `30` = 6 months, `60` = 12 months, `D`/`W`/`M` = 24 months.
  - Time table: `range` is at most 60 minutes (was 365).

## v2.4.0

### Added
- `Analysis.GetLargeOrders` (`GET /analysis/large-orders/{code}`, realtime): the day's largest aggressor orders (up to 300) with side, lot, value, VWAP, trade count, broker and foreign flag.
- `Analysis.GetFootprint` (`GET /analysis/footprint/{code}`, realtime): volume per minute per price, split by aggressor side.
- `Analysis.GetCandleBrokers` (`GET /analysis/candle-brokers/{code}`): aggressive and passive brokers, net per broker and foreign lots for a time window of up to 1 hour.
- Types: `LargeOrdersParams` / `LargeOrdersResponse`, `FootprintParams` / `FootprintResponse`, `CandleBrokersParams` / `CandleBrokersResponse`.

### Changed
- `Analysis.GetStockRunningTrade`: `limit` now allows at most 500 rows per page (was 1000).
- Batch order book: `time` accepts `HH:mm:ss` as well as `HH:mm`; the nearest snapshot on that date is returned.

## v2.3.0

### Added
- Realtime: `SubscribeStock(ctx, codes)` (stock quote: OHLC, volume, value, freq, IEP/IEV; max 50 codes) and
  `SubscribeIndex(ctx, codes)` (index quotes, all indices when `codes` is empty; max 100 codes), with
  `RealtimeStock` / `RealtimeIndex` delivered to the new `OnStock` / `OnIndex` handlers. New channel constants
  `ChannelStock` and `ChannelIndex` for `Unsubscribe`; both channels are replayed after reconnect.

## v2.2.0

### Added
- Webhook helpers (beta, standard library only): `VerifyWebhook(body, header, secret, ...)`,
  `VerifyWebhookSignature(...)`, `ParseWebhook(body)`, `WithWebhookTolerance`, `*WebhookError`
  (`Reason`: `timestamp` | `signature` | `payload`), `WebhookEvent` with `Name()` and typed data helpers
  (`UpdateData`, `AlertTriggeredData`, `AlertDisabledData`, `TestData`, `QuotaData`).
- WebSocket client (beta, Elite plan) for running trades and order books: `client.Realtime()` /
  `NewRealtime(apiKey, url)`, `SubscribeTrades`, `SubscribeOrderbook`, `Unsubscribe`, `Ping`, `Close`,
  `Run(ctx, RealtimeHandlers{...})`, automatic reconnect with subscription replay (`WithReconnect(false)` disables).
- Dependency `github.com/coder/websocket` v1.8.13.

## v2.1.0

Regenerated from the latest OpenAPI spec (Invezgo API 1.2, 109 endpoints).

### Added
- `client.Analysis.GetFlowOfFunds(ctx, code, FlowOfFundsParams{...})`: Flow of Funds (revenue → profit flow per period, with nodes, links and bridge) for `/analysis/flow-of-funds/{code}`.
- `client.Analysis.GetFreeFloat(ctx, code, FreeFloatParams{...})`: free float composition over time for `/analysis/free-float/{code}`.
- `type` filter on `client.Analysis.GetDisclosure` (30 disclosure categories).
- `id` field on disclosure items; `foreign_*` breakdown fields on shareholder classification and classify-table responses.

### Changed
- Screener and alert `formula` now accepts up to 2048 characters.
- Order book `time` accepts `HH:mm:ss` as well as `HH:mm`.
- Usage logs `limit` maximum raised to 520000.

## v2.0.0

Major release: the SDK is rebuilt and generated from the official OpenAPI specification (Invezgo API 1.2).

### Added
- Module path `github.com/invezgo/invezgo-go-sdk/v2` (Go 1.21+).
- 107 endpoints in 11 resources (`client.Analysis`, `client.Batch`, `client.Search`, `client.Screener`,
  `client.Usage`, `client.Watchlists`, `client.Journals`, `client.Portfolios`, `client.Alerts`,
  `client.Posts`, `client.Trades`) with typed responses, params, request bodies and enums.
- In-memory LRU cache enabled by default (TTL 60s, realtime 5s, max 1000 entries / 32 MiB),
  automatic purge of personal data after mutations, `client.ClearCache()`.
- Automatic API key rotation on HTTP 429 (`WithAdditionalAPIKeys`): per-minute limits block the key for
  that endpoint only, monthly quota blocks the whole key; honours `Retry-After` / `X-RateLimit-Reset`.
- Typed errors `*APIError` and `*RateLimitError` with helpers `IsAuthentication`, `IsPaymentRequired`,
  `IsNotFound`, `IsValidation`, `IsRateLimited`, `IsServerError`.
- `FlexFloat`/`FlexInt` for numbers that may be sent as strings, `Ptr()` for optional fields.
- `docs/API.md` reference.

### Changed (breaking)
- `NewClient` returns `(*Client, error)`.
- Methods are grouped by resource: `client.GetStockList(ctx)` → `client.Analysis.GetStockList(ctx)`.
- Query parameters use `<Name>Params` structs; dates are `YYYY-MM-DD` strings.
- `APIError.ErrorType` → `APIError.ErrorText`.

### Removed
- Endpoints not in the official spec (AI, profile, membership, recommendation, journal file extraction).

### Migrating from v1

1. Update the import path and dependencies:

   ```go
   // v1
   import "github.com/invezgo/invezgo-go-sdk"
   // v2
   import "github.com/invezgo/invezgo-go-sdk/v2"
   ```

   ```bash
   go get github.com/invezgo/invezgo-go-sdk/v2 && go mod tidy
   ```
2. `NewClient` now returns an error: `client, err := invezgo.NewClient(key)`.
3. Methods are grouped by resource: `client.GetStockList(ctx)` → `client.Analysis.GetStockList(ctx)`,
   `client.ListWatchlist(ctx)` → `client.Watchlists.List(ctx, nil)`, and so on.
4. Query parameters are `<Name>Params` structs. Dates are `YYYY-MM-DD` strings instead of `time.Time`;
   optional fields are pointers set with `invezgo.Ptr(...)`.
5. Response type names follow the OpenAPI spec (`[]StockListItem`, `*TopChangeResponse`, ...).
6. Errors: `*invezgo.APIError` (`ErrorType` → `ErrorText`), `*invezgo.RateLimitError`, and the `IsXxx` helpers.
7. Caching and key rotation are enabled by default; use `invezgo.WithoutCache()` to keep v1 behaviour.
8. Endpoints that are not in the official spec were removed (AI, profile, membership, recommendation,
   journal file extraction).

## v1.0.0
- Initial release.

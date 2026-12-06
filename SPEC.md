# FX Rates Service — Spec (lightweight)

> Practice project for the StoneX interview (Mon, Dec 7, 2026).
> One spec file, no Spec Kit cycle. Code and docs in English.

## 1. Purpose and scope

A single .NET API that:

1. Keeps exchange rates in its own database, refreshed in the background from the Frankfurter API, so user requests never wait on the external API.
2. Lets a user create a currency conversion order with the latest stored rate, then confirm or cancel it, with optimistic concurrency.

**In scope:** runs locally with `docker compose up` (API + SQL Server).
**Out of scope:** cloud deployment, Kubernetes, CI/CD, authentication, a UI, OpenTelemetry (stretch only).

Supported currencies: **COP, USD, EUR**.

## 2. Domain model

### ExchangeRate
| Field | Type | Notes |
|---|---|---|
| Id | int | PK |
| BaseCurrency | string(3) | e.g. USD |
| QuoteCurrency | string(3) | e.g. COP |
| Rate | decimal(18,8) | 1 Base = Rate Quote |
| RateDate | DateOnly | date published by the source |
| FetchedAt | DateTimeOffset | when we stored it |

Unique index on `(BaseCurrency, QuoteCurrency)`: we keep only the latest rate per pair (upsert).

### ConversionOrder
| Field | Type | Notes |
|---|---|---|
| Id | Guid | PK |
| FromCurrency | string(3) | |
| ToCurrency | string(3) | |
| Amount | decimal(18,2) | > 0 |
| AppliedRate | decimal(18,8) | rate at creation time |
| ConvertedAmount | decimal(18,2) | Amount × AppliedRate, rounded to 2 decimals |
| Status | enum | Pending, Confirmed, Cancelled |
| CreatedAt / UpdatedAt | DateTimeOffset | |
| RowVersion | byte[] | `[Timestamp]` → SQL Server `rowversion`, concurrency token |

## 3. Endpoints

| Method | Route | Success | Errors |
|---|---|---|---|
| GET | `/rates` | 200 — all stored rates | 503 if no rates stored yet |
| GET | `/rates/{from}/{to}` | 200 — one rate | 400 unsupported currency · 404 pair not stored |
| POST | `/orders` | 201 + `Location` | 400 validation · 503 no rate available |
| GET | `/orders/{id}` | 200 — order incl. `version` | 404 |
| PUT | `/orders/{id}/confirm` | 200 — updated order | 404 · 409 |
| PUT | `/orders/{id}/cancel` | 200 — updated order | 404 · 409 |

- `POST /orders` body: `{ "from": "USD", "to": "COP", "amount": 1000 }`
- Confirm / cancel body: `{ "version": "AAAAAAAAB9E=" }` (the base64 `RowVersion` the client read with `GET /orders/{id}`).
- Read endpoints use `AsNoTracking`.
- Stretch: replace the body `version` with `ETag` / `If-Match` headers.

## 4. Business rules

**Rates refresh**
- R1. `RatesRefresher` (`BackgroundService`) runs every `RatesRefresh:IntervalMinutes` (default 5) using `PeriodicTimer`, and reads the interval with `IOptionsMonitor`, so a change in `appsettings.json` applies without restarting.
- R2. Each cycle creates a scope with `IServiceScopeFactory` and resolves `AppDbContext` and `FrankfurterClient` from it.
- R3. It calls `GET {BaseUrl}/v2/rates?base=USD&quotes=COP,EUR` once per cycle and derives the other pairs:
  inverse (`COP→USD = 1 / USD→COP`) and cross (`EUR→COP = USD→COP / USD→EUR`).
  ⚠️ Check the real JSON shape of `/v2/rates` before writing the DTO.
- R4. If a cycle fails (timeout, 5xx, bad JSON), it logs a warning, keeps the last stored rates and tries again next cycle. One failure never stops the service (`try/catch` per iteration). It stops cleanly when `stoppingToken` is cancelled.
- R5. `FrankfurterClient` is a typed client registered with `AddHttpClient` + `AddStandardResilienceHandler` (retries, timeout, circuit breaker).

**Orders**
- R6. `amount > 0`, max 2 decimals; `from` ≠ `to`; both supported.
- R7. An order uses the latest stored rate at creation; the rate never changes afterwards.
- R8. Transitions: Pending → Confirmed, Pending → Cancelled. Confirmed and Cancelled are final.
- R9. Invalid transition → 409 `invalid_transition`.
- R10. `version` doesn't match the current `RowVersion` (someone changed the order first) → EF throws `DbUpdateConcurrencyException` → 409 `concurrency_conflict`. No automatic retry.

## 5. Errors and logging

- One global `IExceptionHandler`; every error is `ProblemDetails` with `traceId`, never a stack trace.

| Exception | Status |
|---|---|
| Validation | 400 |
| NotFound | 404 |
| InvalidTransition / DbUpdateConcurrencyException | 409 |
| RatesUnavailable | 503 |
| Anything else | 500 |

- Structured logging with `ILogger<T>` and message templates, e.g. `"Order {OrderId} confirmed"`. No sensitive data.

## 6. Configuration (`appsettings.json`)

```json
{
  "ConnectionStrings": { "Default": "Server=sqlserver;Database=FxRates;..." },
  "Frankfurter": { "BaseUrl": "https://api.frankfurter.dev", "TimeoutSeconds": 10 },
  "RatesRefresh": { "IntervalMinutes": 5 }
}
```

## 7. Acceptance criteria

1. **Given** the app starts, **when** the first cycle runs, **then** rates for all 6 pairs are stored.
2. **Given** Frankfurter is down, **when** a cycle runs, **then** a warning is logged and `GET /rates` still returns the last stored rates.
3. **Given** no rates are stored yet, **when** I call `GET /rates`, **then** I get 503 ProblemDetails.
4. **Given** valid input, **when** I `POST /orders`, **then** I get 201 with a Pending order whose `ConvertedAmount = Amount × AppliedRate`.
5. **Given** `amount = 0` or an unsupported currency, **when** I `POST /orders`, **then** I get 400.
6. **Given** a Pending order and its current version, **when** I confirm it, **then** it is Confirmed and the version changes.
7. **Given** two clients read the same order, **when** both confirm with the same version, **then** one gets 200 and the other 409 `concurrency_conflict`.
8. **Given** a Confirmed or Cancelled order, **when** I confirm or cancel it, **then** I get 409 `invalid_transition`.
9. **Given** I change `IntervalMinutes` while the app runs, **when** the current cycle ends, **then** the next one uses the new interval.

## 8. Solution layout

```
FxRates.sln
src/
  FxRates.Api/             endpoints, IExceptionHandler, Program.cs, appsettings
  FxRates.Domain/          ExchangeRate, ConversionOrder, rules, exceptions
  FxRates.Infrastructure/  AppDbContext, migrations, FrankfurterClient, RatesRefresher
tests/
  FxRates.IntegrationTests/  (stretch) WebApplicationFactory + Testcontainers
docker-compose.yml          api + sqlserver
```

## 9. Interview topic map

| Topic | Where you practice it |
|---|---|
| DI lifetimes / captive dependency | R2: singleton `RatesRefresher` → scope → scoped `AppDbContext` |
| IHttpClientFactory, typed client, Polly | R5: `FrankfurterClient` |
| IOptions vs IOptionsMonitor | R1 |
| DbContext, AsNoTracking | Read endpoints |
| Optimistic concurrency | R10 + criterion 7 |
| Middleware, ProblemDetails | Section 5 |
| BackgroundService, PeriodicTimer, cancellation | R1, R4 |
| Structured logging | Section 5 |
| Integration testing | Stretch: tests project |

## 10. Plan

- **Sat:** solution + Domain, `AppDbContext` + first migration, `FrankfurterClient`, docker compose with SQL Server.
- **Sun:** `RatesRefresher`, order endpoints + concurrency, `IExceptionHandler`, logs. Stretch: one integration test for criterion 7.
- **Mon:** interview. Explain each piece out loud: what it does and why.

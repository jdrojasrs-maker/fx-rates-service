# FX Rates Service

Practice project for an interview. Full spec in `SPEC.md` (source of truth). Code and docs in English.

## What it is
Single .NET API (SQL Server, EF Core) that:
1. Stores FX rates (COP, USD, EUR) refreshed in the background from Frankfurter, so requests never call the external API.
2. Creates conversion orders with the latest stored rate; confirm/cancel with optimistic concurrency.

Out of scope: cloud, k8s, CI/CD, auth, UI, OpenTelemetry (stretch).

## Layout
```
src/FxRates.Api             endpoints, IExceptionHandler, Program.cs
src/FxRates.Domain          ExchangeRate, ConversionOrder, rules, exceptions
src/FxRates.Infrastructure  AppDbContext, migrations, FrankfurterClient, RatesRefresher
tests/FxRates.IntegrationTests  (stretch) WebApplicationFactory + Testcontainers
docker-compose.yml          api + sqlserver  (run: docker compose up)
```

## Endpoints
- `GET /rates` (503 if empty) · `GET /rates/{from}/{to}` (400 unsupported, 404 not stored)
- `POST /orders` `{from,to,amount}` → 201 + Location (400, 503)
- `GET /orders/{id}` (includes `version`)
- `PUT /orders/{id}/confirm|cancel` body `{ "version": "<base64 RowVersion>" }` → 200 / 404 / 409

## Key rules
- `ExchangeRate`: unique index `(BaseCurrency, QuoteCurrency)`, upsert only latest. `decimal(18,8)`.
- `RatesRefresher` = `BackgroundService` + `PeriodicTimer`; interval from `IOptionsMonitor` (`RatesRefresh:IntervalMinutes`, default 5), hot-reloadable.
- Each cycle: new scope via `IServiceScopeFactory` (avoid captive dependency) → `AppDbContext` + `FrankfurterClient`.
- One call `GET {BaseUrl}/v2/rates?base=USD&quotes=COP,EUR`; derive inverse and cross pairs (6 pairs total). **Verify real JSON shape before writing the DTO.**
- Cycle failure: log warning, keep last rates, try-catch per iteration, stop cleanly on `stoppingToken`.
- `FrankfurterClient`: typed client, `AddHttpClient` + `AddStandardResilienceHandler`.
- Orders: amount > 0 and max 2 decimals; from ≠ to; both supported. Rate fixed at creation; `ConvertedAmount = round(Amount × AppliedRate, 2)`.
- Status: Pending → Confirmed | Cancelled; both final. Invalid transition → 409 `invalid_transition`.
- `RowVersion` (`[Timestamp]`) mismatch → `DbUpdateConcurrencyException` → 409 `concurrency_conflict`. No auto-retry.
- Read endpoints use `AsNoTracking`.

## Errors and logging
- Single global `IExceptionHandler`; always `ProblemDetails` with `traceId`, never stack traces.
- Validation 400 · NotFound 404 · InvalidTransition/Concurrency 409 · RatesUnavailable 503 · else 500.
- Structured `ILogger<T>` message templates (`"Order {OrderId} confirmed"`); no sensitive data.

## Config (`appsettings.json`)
`ConnectionStrings:Default`, `Frankfurter:BaseUrl` (`https://api.frankfurter.dev`) + `TimeoutSeconds`, `RatesRefresh:IntervalMinutes`.

## Working notes
- Keep it lightweight: one spec file, no Spec Kit cycle.
- The goal is interview prep (Mon 2026-12-07): favor clear, explainable code over cleverness; be ready to explain each piece (DI lifetimes, IHttpClientFactory/Polly, IOptionsMonitor, optimistic concurrency, BackgroundService, ProblemDetails).
- Acceptance criteria are in `SPEC.md` §7; stretch: integration test for criterion 7 (two clients confirming with same version → 200 + 409).

## How we work
- Claude writes the code, one piece at a time, following the order in SPEC.md §10.
- Before writing each piece, Claude says in 2–3 lines what it will build and why.
- After each piece, Claude explains the key decisions (in Spanish) and asks me
  1–2 interview-style questions about it before moving on. Wait for my answer.
- I review every change; small commits, one per piece, only after I approve.
- For interview topics (DI scope in RatesRefresher, typed client + resilience,
  IOptionsMonitor, rowversion → 409, IExceptionHandler), give a short model answer
  in English I can practice out loud.
- Keep code simple and explainable; no extra layers or libraries beyond the spec.
- Honest corrections, no sugar-coating. Conversation in Spanish; code and docs in English.

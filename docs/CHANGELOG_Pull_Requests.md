# Changelog de Pull Requests

Registro del título y la descripción de cada PR, tal como se pegaron en GitHub (en inglés). El más nuevo arriba.
El detalle técnico por commit está en [`Backend/CHANGELOG.md`](../Backend/CHANGELOG.md) y el contrato HTTP en [`docs/API_Frontend.md`](API_Frontend.md).

### 2026-12-09 · feature/frontend-skill → develop

**Last commit:** `864850a` — `docs: add frontend rules skill for the web app`

**Title:** docs: add frontend rules skill for the web app

**Description:**

## Summary

Adds a project skill with the frontend rules for `App/` (React 19 + shadcn/ui + Tailwind 4), so every UI change follows the same conventions. The rules cite GoogleChrome/modern-web-guidance guides by id, pinned to a commit, and say how to adapt them to React and shadcn. Documentation only: no code or dependency changes.

## Changes

### .claude/skills/frontend-web
- Browser support: Baseline Widely available without fallbacks (stricter than Tailwind's floor); newer features only behind feature detection, no new dependencies or polyfills without asking.
- Interactive components (Dialog, Select, menus, toasts with `sonner`) come from shadcn/Radix via the pinned CLI (`shadcn@4.23.0`), checking a component's npm dependencies with `shadcn view` before adding it; the guides act as a behavior and accessibility checklist.
- Styles: Tailwind classes and `src/index.css` tokens only, mobile first, dark mode via `prefers-color-scheme` (and what to move together if a theme toggle is added).
- Forms: shared validation constants from `@expense-tracker/types`, `onTouched` validation, `autoComplete`, accessible errors. Amounts as `inputMode="decimal"` text, locale-aware, ambiguous input rejected and the normalized value kept in form state; the exact parsing rule is designed with tests in the expenses story (#9).
- Dates as `YYYY-MM-DD` end to end: today's date built from local parts (never `toISOString()`), no mixing of local and UTC when displaying. Amounts with `Intl.NumberFormat` using a format locale per language (`es-AR`, `en-US`), totals per currency.
- Tables, data and security (TanStack Query, `httpOnly` session cookie, no tokens in storage, no `dangerouslySetInnerHTML` with user data), accessibility and Testing Library queries by role.
- Guides are read from a local global copy or from GitHub at the pinned commit; the `npx ...@latest` command they cite is never run.

### Docs
- `CLAUDE.md` points to the skill before touching UI, styles or forms.
- `docs/Decisiones_Tecnicas.md`: decision "2026-11-24 · Reglas de frontend", including why the official skill (unpinned `npx`, telemetry) is not used.

### 2026-11-22 · feature/gateway-rate-limit → develop

**Last commit:** `4d6b909` — `fix(gateway): measure rate limit fallback timing with a monotonic clock`

**Title:** feat(gateway): add Valkey-backed rate limit with an in-memory fallback and move translations to core

**Description:**

## Summary

Adds rate limiting to the Gateway: a fixed window per client IP and per endpoint, counted in Valkey so every Gateway instance shares the count. If Valkey fails, each instance counts in memory, so the API is never left without a limit. Translations move from the Gateway to `core`. The in-memory fallback is a degraded mode: it does not protect against distributed attacks, which AWS WAF in front of the ALB will cover at the infra stage.

## Changes

### Backend/Gateway
- One rate limit middleware, registered before body parsing. Over the limit it returns 429 `TOO_MANY_REQUESTS` with `Retry-After`.
- Rate limit table (`RateLimits.ts`): a general limit (10 per second, overridable with `RATE_LIMIT_GENERAL_MAX`), per-endpoint overrides and exemptions (`GET /isAlive`). The App refuses to start if a rule or exemption points to a route that does not exist.
- The target endpoint is resolved before routing with Express matchers; routers are mounted without prefix.
- Client key: IPv6 counted per /64 block, IPv4-mapped addresses (also in hex) counted as IPv4.
- `ValkeyRateLimitStore`: atomic `INCR` + `EXPIRE` Lua script, sent as `EVALSHA`. Client: `iovalkey`, 250 ms command timeout, no offline queue. Connection errors are logged at most every 30 s, without the URL.
- `FallbackRateLimitStore`: counts in Valkey and falls back to memory when it fails. A circuit breaker sends everything to memory for 5 s after a failure, then a single request probes Valkey. Every Valkey call is capped at 1 s, so a call that never answers cannot hang the request.
- `InMemoryRateLimitStore`: capped at 100,000 keys. When full, existing counts are kept and new keys pass uncounted, with a throttled `warn`. Expired keys are purged once per second, and at most once every 100 ms when the store is full.
- Timing inside the stores uses a monotonic clock (`performance.now()`), so an NTP step cannot keep expired keys alive or reset counts. Window numbers still come from the wall clock, because instances have to agree on them.
- New required variable `VALKEY_URL` (`redis://` or `rediss://` with a host; the error message never shows its value).
- Malformed route parameters map to 400 `MALFORMED_REQUEST`.
- Mutation testing with Stryker (`pnpm --filter @expense-tracker/gateway mutation`).

### Packages/core
- Translations, translation keys and `createTranslator` (i18next) move here from the Gateway.
- New `ErrorCode.TOO_MANY_REQUESTS`, mapped to gRPC `RESOURCE_EXHAUSTED`.

### CI and tooling
- Gateway integration tests run against Valkey in CI (`docker compose up --wait postgres valkey`).
- dependency-cruiser: only the Gateway and DataAccess may use Valkey clients.
- `pnpm-workspace.yaml` pins `express>router` to 2.2.0, because endpoint resolution reads the Express 5 router internals.

### Tests
- Middleware (limits, overrides, exemptions, 429 and `Retry-After`, store failure), endpoint resolution, client key, env config.
- Stores: in-memory (expiry, cap, purge performance, clock jumps), fallback (breaker, probe, 1 s cap, late answers, log throttling), Valkey client (fast failure, no password in logs, log throttling), and Valkey integration tests.

### docs
- `Decisiones_Tecnicas.md`: rate limit decisions, translations in `core`, Stryker, and the fallback as a degraded mode.
- `API_Frontend.md`: the 429 response and its code. `Desarrollo_Local.md`: Valkey setup. `backlog.md`: tanda 6 done.

## Endpoints

No new routes. Every route except `GET /isAlive` can now answer 429 `TOO_MANY_REQUESTS` with a `Retry-After` header.

### 2026-11-15 · feature/grpc-errors-and-deadlines → develop

**Last commit:** `0098175` — `feat(core): rebuild AppError across gRPC hops and propagate the deadline`

**Title:** feat(core): rebuild AppError across gRPC hops and propagate the deadline

**Description:**

## Summary

Finishes the gRPC plumbing the first user story needs. An error code raised in a lower layer now reaches the Gateway unchanged, the request deadline is shared across hops instead of restarting at each one, and the logs carry more context: the caller's IP, the gRPC method and one completion line per hop. No new routes.

## Changes

### Packages/core
- `callUnary` always rejects with an `AppError`. It uses the `ErrorCode` sent in the gRPC `details`; without one it decides by gRPC status (`UNAVAILABLE` and `DEADLINE_EXCEEDED` become `SERVICE_UNAVAILABLE`, anything else `INTERNAL`). Codes that describe the client's HTTP request (`MALFORMED_REQUEST`, `PAYLOAD_TOO_LARGE`) do not cross layers: from an inner layer they arrive as `INTERNAL`. The original gRPC error is kept as `cause`. Errors that grpc-js throws before sending the call are converted too.
- `grpcStatusFromError`: one gRPC status per `ErrorCode`, in a `Record<ErrorCode, status>` table, so a new code cannot be added without choosing its status. An unknown code falls back to `INTERNAL`.
- Deadline propagation: `handleUnary` stores the incoming call deadline in the request context, and `callUnary` uses the earlier of that deadline and its own 3 s limit.
- Request context is now a typed object (`requestId`, `deadline`, `clientIp`, `grpcMethod`) with one getter each. `runWithRequestContext` replaces `runWithRequestId`.
- Logger: adds `client_ip` and `grpc_method` to every line when the context has them.
- `handleUnary` logs one `grpc request completed` line per call with `grpc_status`, `error_code`, `duration_ms` and `cancelled` (true when the caller had already given up), plus a `warn` line at the moment the caller gives up, so a handler that never finishes still leaves a trace. It also turns a synchronous throw in a handler into `INTERNAL` and validates the request id received in the metadata.
- Logger redaction: passwords, tokens, session ids, emails, cookies and `authorization` are replaced with `[REDACTED]`, up to two levels deep.
- Log levels: only service failures (`INTERNAL`, `UNAVAILABLE`) are logged at `error` level; a domain error such as `NOT_FOUND` is an expected response.

### Backend/Gateway
- Stores the caller's IP in the request context, so every log line of the request includes `client_ip`. New optional variable `TRUSTED_PROXY_HOPS` (default 0, maximum 5) sets Express `trust proxy`: with 0, `X-Forwarded-For` is ignored because any client can forge it. A forwarded value that is not an IP falls back to the connection address.
- Request log: adds `user_agent` (cut to 200 characters), cuts the path of unmatched requests to 200 characters, and the logged route keeps the router prefix when the handler fails (it used to log `/:id` instead of `/expenses/:id`).
- `checkBusinessHealth` no longer wraps errors: the right `AppError` comes from `callUnary`.

### Backend/Business
- `checkDataAccessHealth` no longer wraps errors.

### Tests
- `core`: end-to-end tests for `callUnary` + `handleUnary` against a minimal gRPC service defined in the test (errors, deadlines, logs), plus context and log redaction tests.
- Gateway: request log (route, user agent) and client IP (with 0, 1 and 2 trusted proxies, and validation of `TRUSTED_PROXY_HOPS`).
- Two existing `core` tests now call `runWithRequestContext`.

### docs
- `docs/Decisiones_Tecnicas.md`: new entry for this batch, and a checklist for the infra stage on `TRUSTED_PROXY_HOPS` (the load balancer must only be reachable through CloudFront).
- `docs/backlog.md`: plan for the next batches, including the rate limit design.
- `docs/API_Frontend.md`, `docs/Desarrollo_Local.md`, `CLAUDE.md` (TDD as the way of working), `Backend/CHANGELOG.md` and this file.

## Endpoints

No new routes.

- `GET /isAliveChain`: now answers 500 `INTERNAL` when an inner layer fails unexpectedly (it was always 503). 503 `SERVICE_UNAVAILABLE` remains for a layer or the database not answering. The cutoff is 3 s in total, not per hop.

### 2026-11-15 · feature/service-dependencies → develop

**Last commit:** `43c3cc1` — `refactor(backend): pass service dependencies as a defaulted last parameter`

**Title:** refactor(backend): pass service dependencies as a defaulted last parameter

**Description:**

## Summary

Service functions no longer look up their dependencies inside the function body. Each one now takes them as its last parameter: a destructured object where every dependency defaults to the tsyringe container. The signature shows what a service depends on, and a unit test can pass a fake directly, without the container or a fake gRPC server. Also documents the rule for layers 4 and 5 (ports and adapters). No behavior changes.

## Changes

### Backend
- Gateway `checkChainHealth`, Business `checkHealth` and Data Access `checkHealth`: the dependency moves from a `container.resolve(...)` call in the body to the last parameter, `{ dependency = container.resolve(...) } = {}`. A test can replace one dependency while the others still come from the container. Controllers are unchanged.
- Business and Data Access: `checkHealth` now declares the gRPC request as its first parameter (`_request`), which is what `handleUnary` passes.
- New unit tests for the three services that pass the dependency by hand. The Gateway one covers the "Business reports not ok" case, which had no test.

### docs
- `docs/Decisiones_Tecnicas.md`: new entry. `5.ExternalServices` makes the raw outbound call; `4.Repositories` is the adapter behind an interface that only uses domain types (never ts-proto messages or Drizzle rows), so replacing an external service only touches layer 5 and the adapter. Also records the dependency convention and the alternatives that were discarded.
- `CLAUDE.md`: the same two conventions.
- `Backend/CHANGELOG.md` and this file.

## Endpoints

No changes.

### 2026-11-15 · feature/app-skeleton → develop

**Last commit:** `d189c64` — `feat(app): add web app skeleton with end-to-end health check`

**Title:** feat(app): add web app skeleton with end-to-end health check

**Description:**

## Summary

Adds the web app skeleton (`App/`): Vite + React 19 with Tailwind 4, shadcn/ui, TanStack Query and i18next (es / en). Its only screen is a status card that calls the end-to-end health check (`/isAliveChain`) and shows whether the whole chain works. The app always calls the Gateway through `/api` on its own origin. Locally, Vite proxies `/api` to the Gateway; on AWS, CloudFront will do the same. No backend code changes.

## Changes

### App
- Vite 8 + React 19 + TypeScript 7 (`tsc --noEmit` for type checks), `@/` path alias.
- Tailwind 4 + shadcn/ui (neutral theme, light/dark following `prefers-color-scheme`, including the `dark:` variant), `Button` and `Card` components.
- i18next with its own instance, Spanish by default and English, with typed keys.
- `apiClient`: `apiGet` unwraps `{ data }` and throws `ApiError` with the Gateway's `code` and translated `message`. Network failures and 2xx responses without the `data` envelope use the `NETWORK` code.
- `ChainHealthCard` + `useChainHealth` (TanStack Query, no silent retries): shows loading, OK, or the error message and code, with a Retry button. A failed retry replaces a previous OK.
- Vite dev proxy: only `/api/...` is forwarded to `GATEWAY_URL` (default `http://localhost:3000`), with the prefix removed.
- 5 Vitest + Testing Library tests.

### Repository and tooling
- oxlint: `react`, `jsx-a11y` and `vitest` plugins.
- dependency-cruiser also checks `App/src`, with new rules: the app cannot import backend code (only the future `Packages/types`), and the backend cannot import the app. A `tsconfig.depcruise.json` resolves the app's `@/` alias, and a new `not-to-unresolvable` rule fails on any import it cannot resolve, so no import silently skips the other rules.
- Root `typecheck` and `test` no longer build the app bundle; `pnpm build` (and CI) still do.

### docs
- `docs/Decisiones_Tecnicas.md`: web app skeleton decisions, and a new entry on configuration and secrets on AWS (Secrets Manager, task definitions / SSM Parameter Store, one IAM role per service, and pending internal-traffic items from the bootstrap security review: verified TLS to RDS, private subnets and security groups for plaintext gRPC).
- `docs/Desarrollo_Local.md`, `README.md`, `CLAUDE.md`: how to run the app.
- `docs/API_Frontend.md`: the app calls the Gateway through `/api`.
- `Backend/CHANGELOG.md` and this file.

## Endpoints

No new routes. The app reaches the existing Gateway routes through `/api` (for example, `/api/isAliveChain` → `/isAliveChain`).

### 2026-11-14 · feature/bootstrap → develop

**Last commit:** `d885c89` — `chore: bootstrap three-layer backend with gRPC, PostgreSQL, CI and docs`

**Title:** chore: bootstrap three-layer backend with gRPC, PostgreSQL, CI and docs

**Description:**

## Summary

Bootstraps the project: a pnpm monorepo with three backend services (Gateway, Business, Data Access) that talk over gRPC, PostgreSQL and Valkey in Docker, architecture rules enforced by tooling, CI on GitHub Actions, and the project documentation. The only functional routes are health checks; the first user story (sign up and log an expense) comes next.

## Changes

### Repository and tooling
- pnpm workspace at the root (`App/`, `Backend/*`, `Packages/*`), Node 24, TypeScript 7 (`tsc` for build and type checks).
- Jest transformed with SWC, oxlint, dependency-cruiser with layer rules: no imports between services, no imports across domains, no skipped layers, and only Data Access may import `pg` / `drizzle-orm`.
- pnpm supply-chain settings: 7-day `minimumReleaseAge`, `blockExoticSubdeps`, `trustPolicy: no-downgrade`, explicit `allowBuilds`.
- `docker-compose.yml`: PostgreSQL 18 and Valkey 8, bound to `127.0.0.1` on ports 5433 / 6380.
- `.env.example` at the root (Compose) and in each service.

### Packages
- `proto`: `health.v1.HealthService`, linted with `buf` and compiled with `ts-proto`.
- `core`: `AppError` + `ErrorCode` (including `MALFORMED_REQUEST`, `PAYLOAD_TOO_LARGE`), `handleUnary` / `callUnary` gRPC helpers that propagate the request id and send error codes in `details`, a pino logger with `request_id` via `AsyncLocalStorage`, and `readRequiredEnv`.
- `testing`: fake gRPC health server and a silent logger.

### Backend/Gateway
- Express 5 with helmet, a 50 kb JSON body limit, `x-powered-by` disabled.
- `x-request-id` accepted only if it matches `^[A-Za-z0-9-]{1,64}$`; otherwise a UUID is generated.
- Error handler: `{ error: { code, message } }` with the real HTTP status, translated with i18next. Body-parser errors map to 400 / 413 instead of 500, and the handler respects `res.headersSent`.
- One structured log line per request, written on `close` and including aborted requests.
- `listen` errors and `unhandledRejection` log `fatal` and exit with code 1; the gRPC client is closed on shutdown.

### Backend/Business
- Health check that calls Data Access over gRPC (Service → Repository → External service, tsyringe DI).
- Exits on `unhandledRejection`; the gRPC client is closed on shutdown.

### Backend/DataAccess
- Drizzle ORM + `pg` with a pool that has connection, statement and query timeouts and an idle-error listener.
- Health check runs `select 1` against PostgreSQL and returns `SERVICE_UNAVAILABLE` when the database is down.
- `Database/Init/01-CreateRoles.sh`: `expense_migrator` owns the schema (DDL); `expense_app` gets DML only through default privileges.
- Scripts: `test:integration`, `db:generate`, `db:migrate`.

### Tests
- 18 unit tests (no Docker needed), including 400 / 413 responses and request-id propagation across services.
- 3 integration tests against the Docker PostgreSQL: the app role cannot create or drop tables but can read and write what the migrator creates.

### CI (`.github/workflows/ci.yml`)
- Jobs: checks (build, typecheck, tests, lint, depcruise), integration tests (Compose PostgreSQL with random per-run passwords), and a gitleaks scan over the full history.
- Read-only permissions, `persist-credentials: false`, actions pinned to commit SHAs, gitleaks binary verified by SHA-256.

### docs
- `README.md` (English), `LICENSE` (MIT).
- `docs/Decisiones_Tecnicas.md`, `docs/Desarrollo_Local.md`, `docs/backlog.md`, `docs/API_Frontend.md`, `Backend/CHANGELOG.md`, and this file.

## Endpoints

| Method | Path | Change |
|---|---|---|
| GET | `/isAlive` | New: Gateway liveness |
| GET | `/isAliveChain` | New: Gateway → Business → Data Access → PostgreSQL |

Every route can now return 400 `MALFORMED_REQUEST` (unreadable JSON) and 413 `PAYLOAD_TOO_LARGE` (body over 50 kb).

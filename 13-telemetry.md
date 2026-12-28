# Telemetry Policy

**Concept.** Telemetry exists to explain the system's state and failures without
duplicating noise. The application decides events and business context; the
Turystack libs provide logger, metrics, tracing and provider integration.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an `ARC-…` law is
> cited and never restated: `turystack-backend-pattern` › *How a section is
> written*. Observability is almost entirely constitutional, so this file is
> mostly a placement guide.

---

**Rules defined here:** `TEL-4` · `TEL-5` — the law is the *Invariants* table below;
every ❌ item cites the id it violates.

**Retired ids:** `TEL-1` · `TEL-2` · `TEL-3` — retired, not renumbered. A
review or commit citing one points at a rule that no longer exists; the number
is never reused.

## 🌐 Generic pattern (portable — stack-independent)

### Invariants (the law the gates enforce)

| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| TEL-4 | A frequent read logs at `debug`; a completed mutation/action at `info`; an unexpected failure at `error` | constitutional | `grit:log-level` | Where to record / ❌ |
| TEL-5 | Every HTTP request leaves exactly one access line — route template, status, duration, request and actor ids, client IP and user agent, never a body or the raw URL — written by the server factory, never by the project | constitutional | `gate:access-log` | The access line / ❌ |

Ids are stable across versions; a gap is a law that moved to the constitution.

**Why one access line is a law.** Without it a request that succeeded leaves
no trace at all, and "did my call reach the API, and what did it answer?" has no
answer. With two — the factory's and a hand-made one — every request is counted
twice, in two shapes nobody keeps in step, and the hand-made one is the one that
writes the raw URL with its query string, where a token rides (`ARC-SEC-7`).

**Why the level is a law and not taste.** The level is what decides whether a
signal survives production sampling. A read logged at `info` drowns the
mutations someone will search for during an incident, and a failure logged at
`warn` never reaches the alert that represents impact (`ARC-OBS-7`).

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-OBS-1` | Every operation carries a correlation identifier. | `@turystack/nestjs-context` propagates it from the edge |
| `ARC-OBS-2` | The correlation crosses process boundaries. | the publisher sends it; the handler restores it |
| `ARC-OBS-3` | Logs are structured: stable message plus fields. | `logger.info('order.cancelled', { order_id: order.order_id })`, never interpolation; keys snake_case |
| `ARC-OBS-4` | An error is logged once, at the highest boundary. | the exception filter logs; inner layers rethrow |
| `ARC-OBS-5` | Dimensions are low cardinality. | an identifier may be a log field, never a metric label |
| `ARC-OBS-6` | A business metric is emitted after confirmed success. | after commit, not before the transaction |
| `ARC-OBS-7` | An alert represents actionable impact. | alert on the operation's failure rate, not on one exception |
| `ARC-OBS-8` | Instrumentation never changes behavior. | a telemetry failure never fails the operation |
| `ARC-SEC-7` | Secrets stay out of telemetry. | no `password` or `token` field in a log or span |
| `ARC-LAY-8` | Infra covered by a lib is used directly. | `@turystack/nestjs-logger` / `@turystack/nestjs-observability` injected |

---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack)

### Where to record

| Signal | Owner |
|---|---|
| HTTP request, status, duration and error | the server factory's access line (`TEL-5`) |
| Consumption, retry and DLQ | handler/serverless boundary |
| Completed business operation | use-case |
| External provider call and latency | adapter or the lib's instrumentation |
| Query and connection | database library |

Do not wrap every public method in `try/catch` just to repeat the same error.
Add a local log only when that layer adds context the boundary cannot
reconstruct.

### The access line

`Server.create` of `@turystack/nestjs-server` writes one `http access` line per
request when the response finishes: `method`, `route` (the template,
`/api/v1/console/organizations/:organization_id/members`), `status_code`,
`duration_milliseconds`, the error's `code`, the client's `ip_address`
(`request.ip`: the last `x-forwarded-for` hop, so exactly one proxy in front)
and `user_agent` (cut at 512 characters), and — from the request
context — `request_id`, `actor_id`, `organization_id`. `info` for 2xx/3xx, `warn` for
4xx, `error` for 5xx; `/health` is left out. The project wires nothing and turns
nothing off. The access line is the summary and the exception filter's line the
detail (stack, an error's operator fields and its `metadata`), joined by `request_id`: count
requests and failures on the access line. The concrete rules live in the
lib's README.

### Recommended context

Include `operation`, the outcome, the resource's stable type and the
correlation/trace id when available. Log keys are snake_case, like the wire
and the model: `@turystack/nestjs-context` adds `request_id`, `trace_id`,
`organization_id` and `actor_id` to every line, and `LoggerService` writes the
line's own keys snake_case (`{ durationMilliseconds }` leaves as `duration_milliseconds`) — write
them snake_case at the call anyway, so the code reads like the line. Logs
Insights filters on those names (`filter request_id = "…"`). Identifiers may
appear in structured logs when needed for investigation and allowed by the data
policy; they never become a metric dimension.

### Metrics

`@turystack/nestjs-observability` is registered once at the root of each app
that emits — `apps/api` and `apps/workers` — with
`ObservabilityModule.register({ adapter: 'local' })` on a developer machine and
`adapter: 'cloudwatch'` (its `cloudwatch.namespace` from `METRICS_NAMESPACE`)
on a stage. The module is global, and emission is synchronous and never
throws (`ARC-OBS-8`): `cloudwatch` writes one EMF line per metric to stdout — no
SDK, no call in the request path — and `local` logs each metric through
`LoggerService` under the `Metrics` context. Registering it is already worth it
with no project code: `nestjs-http` finds `MetricsService` and emits, for every
provider call, `HttpRequest` by client, method and status, and, for a streamed
body, `HttpStream` by client and outcome.

What the project adds, and when:

| Tool | When | Example |
|---|---|---|
| `@Measure('<Operation>', { domain })` | an operation whose duration and failure rate are a product signal — checkout, charge, payout, a provider sync — never on every use-case; it emits a duration and a count with `status: 'success' \| 'error'`, which is what the failure-rate alert reads (`ARC-OBS-7`) | `@Measure('ChargeOrder', { domain: 'billing' })` above `@Transactional()` on the operation the delivery calls |
| `MetricsService.count(name, 1, dimensions)` | a business outcome, after it is confirmed (`ARC-OBS-6`) — a payment failed, a refund issued, a webhook rejected | `metricsService.count('PaymentFailed', 1, { method: 'pix' })` |
| `MetricsService.gauge(name, value)` | a point-in-time value a scheduled run measures — invoices overdue, a backlog size | `metricsService.gauge('InvoicesOverdue', overdue.length)` |
| `MetricsService.duration(name, ms, dimensions)` | a duration `@Measure` cannot wrap — a span of work across two calls | — |
| `@Trace('<span>')` | only in an app that configured an OpenTelemetry SDK; until then it is a no-op | — |

`@Measure` stacked above `@Transactional()` measures after the commit, so a
success is never counted for a write that rolled back (`ARC-OBS-6`); placed on
a use-case that joins an orchestrator's transaction, it measures before the
outer commit — put it on the operation the controller or handler calls.
Dimensions are low cardinality (`ARC-OBS-5`): a method, a status, a domain —
never an id. Typed names come from augmenting `MetricMap`.

The concrete transports, exporters and options belong to the documentation of
`@turystack/nestjs-logger` and `@turystack/nestjs-observability`.

### ❌ Never do

- `[ARC-ERR-7]` Logging and swallowing the exception.
- `[ARC-OBS-4]` Logging the same failure in the controller, the use-case and the repository.
- `[ARC-OBS-5]` Using `organization_id`/`user_id` as a metric label.
- `[ARC-OBS-6]` Measuring success before the transaction or integration completes.
- `[ARC-OBS-6]` `@Measure` below `@Transactional()`, or on a use-case inside an orchestrator's transaction — it counts a success before the commit.
- `[ARC-OBS-5]` `@Measure` or `MetricsService.count` with an id in its dimensions.
- `[ARC-LAY-8]` Creating `infrastructure/observability`, `support/logger` or a logger wrapper.
- `[ARC-OBS-3]` Interpolating context into the message string instead of passing fields.
- `[ARC-SEC-7]` Logging a request body that still carries a password or token.
- `[TEL-4]` Logging a list read at `info`, or a failure at `warn`.
- `[TEL-5]` A request-logging middleware of the project's own (`morgan`, `pino-http`, a `response.on('finish')`), or an HTTP app booted with `NestFactory.create` instead of `Server.create`.

# Resilience

**Concept.** Every call to an **external provider** can hang, fail transiently,
or stay broken for ten minutes. The constitution says each of those has a
declared answer; this section says **where the answer lives in a Turystack
backend** and how the three mechanisms compose without multiplying each other.

Postgres, Redis, DynamoDB, SQS, EventBridge, S3, AppSync and Lambda are not in
that list. They are our infrastructure, assumed to be there, and code that
handles their failure is **forbidden** (`ARC-RES-9`).

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> `@turystack/nestjs-resilience`. The split, `XXX-n` versus `XXX-Ln`, and why
> an `ARC-…` law is cited and never restated: `turystack-backend-pattern` ›
> *How a section is written*.

---

**Rules defined here:** `RSL-1` · `RSL-2` · `RSL-3` · `RSL-4` · `RSL-5` — the
law is the *Invariants* table below; every ❌ item cites the id it violates.

## 🌐 Generic pattern (portable — stack-independent)

**RSL-1 — the resilience decision lives at the adapter, not at the caller.**

Timeout, retry and breaker are properties of **the dependency**, not of whoever
happens to call it today. They are declared once, where the process talks to the
outside — the adapter or the library client — so the second and third callers
inherit them instead of each inventing their own. A use-case that wraps its own
call in a retry has forked the policy. **[RSL-1]**

**RSL-2 — an inner timeout is shorter than the budget that contains it.**

A request has a total budget. Everything it calls has to fit inside what is
left, or the outer boundary gives up while the inner call is still politely
waiting. Write the arithmetic down: if the caller allows 3s and the operation
makes two sequential calls, neither may be allowed 3s. **[RSL-2]**

**RSL-3 — retry happens at exactly one level.**

Attempts multiply when they nest. Three attempts around a client that already
retries three times is nine calls against a dependency that is probably already
struggling, and a total latency nobody budgeted. Pick the level that owns the
retry — normally the adapter (`RSL-1`) — and the levels above it propagate the
failure instead of trying again. **[RSL-3]**

**RSL-4 — the breaker is named after the dependency, not the method.**

A circuit exists to stop hammering a sick provider. If every method opens its
own circuit, the provider gets N times the failing traffic before any of them
trip, and the first method to recover tells you nothing about the rest. One
circuit per dependency, shared by every call into it. **[RSL-4]**

**RSL-5 — degradation is a product decision, written per operation.**

"What happens when this dependency is down" is not answered by the retry
policy. Each operation states whether it can serve without the dependency (serve
a stale replica, skip an enrichment, queue the effect) or whether it must fail.
Unstated means fail — but it must be a decision, not an accident. **[RSL-5]**

### Invariants (the law the gates enforce)

| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| RSL-1 | Timeout, retry and breaker are declared at the adapter (or the library client), once per dependency, never at the call site nor on the port's interface | constitutional | `gate:resilience-at-port` | Mechanisms / ❌ |
| RSL-2 | An inner timeout is strictly shorter than the budget containing it | constitutional | `manual` | Budget / ❌ |
| RSL-3 | Retry happens at exactly one level of the call stack | constitutional | `gate:no-nested-retry` | Mechanisms / ❌ |
| RSL-4 | One circuit per dependency, named after it — never one per method | constitutional | `grit:breaker-named` | Mechanisms / ❌ |
| RSL-5 | Every operation over an external provider states whether it degrades or fails | constitutional | `manual` | Degradation |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-RES-1` | Every call to an external provider has a timeout. | `@Timeout(ms)` on the adapter method |
| `ARC-RES-2` | Retry only over potentially transient failure. | the default `retryOn` already refuses 4xx `AppError`s |
| `ARC-RES-3` | Retry uses backoff with jitter and an attempt ceiling. | `@Retry({ attempts, backoff, jitter, maxDelay })` |
| `ARC-RES-4` | Retry requires idempotency. | the retried method is idempotent, or carries a key (`15-idempotency.md`) |
| `ARC-RES-5` | Exhausted attempts go to a permanent-failure strategy. | rethrow so the consumer dead-letters (`ARC-DEL-5`) |
| `ARC-RES-6` | A degraded dependency fails fast instead of consuming the caller. | `@CircuitBreaker({ name, failureThreshold, resetTimeout })` |
| `ARC-RES-7` | Degradation is decided per operation. | `RSL-5`, written in the use-case |
| `ARC-RES-8` | Timeout, retry and degradation are expected and observable failures. | they surface as catalogue errors and metrics, never as silent `null` |
| `ARC-RES-9` | No code handles a failure of our own infrastructure. | the error of the repository, of `CacheService`, of the publisher or of the storage goes up untouched; a `catch` names a business refusal |
| `ARC-IDM-7` | An operation with retry is idempotent. | the pairing rule behind `ARC-RES-4` |
| `ARC-OBS-8` | Instrumentation never changes behavior. | breaker state is reported, never used to fail a healthy call |

---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack/nestjs-resilience)

> Options, defaults and composition order are documented by the library. This
> section decides **what to apply and where**; it does not restate the API.

### Our infrastructure: no handling (`ARC-RES-9`)

A repository, `CacheService`, `LockService`, `PublisherService`,
`StorageService` and any other operation are called plainly. The driver and the
SDK keep their defaults. A request answers 500, a consumer's record goes back to
the queue, the platform alarms: nothing of that is written in the project.

```typescript
// ✅ the error goes up by itself
const cached = await this.cacheService.get<Quote>(key)

// ✅ the catch names the refusal it waits for, and rethrows the rest
try {
  return await this.userRepository.insert(user)
} catch (error) {
  const addressTaken = violatesUnique(error, USER_EMAIL_KEY)

  if (addressTaken) {
    throw new iamExceptions.emailTaken()
  }

  throw error
}

// ❌ [ARC-RES-9] Postgres away becomes "no such product"
const product = await this.getProductUseCase.execute(input).catch(() => undefined)

// ❌ [ARC-RES-9] Redis away becomes a cache miss
try {
  return await this.cacheService.get(key)
} catch {
  return null
}

// ❌ [ARC-RES-9] a second attempt at our own queue, bus or database
await retry(() => this.auditRepository.insert(row))

// ❌ [ARC-RES-9] reading the code of a lost connection
if (error.code === 'ECONNREFUSED') { /* ... */ }
```

When only one refusal is an answer, name it:

```typescript
const product = await this.getProductUseCase
  .execute(input)
  .catch((error: unknown) => {
    if (error instanceof billingCatalogExceptions.productNotFound) {
      return undefined
    }

    throw error
  })
```

The refusals of our own libraries are answers of the same kind, not outages:
`LockError` (someone else holds the lock), `LockLostError` (the lock expired
before `renew()`) and `RateLimitExceededError` go up as they are, a 409 or a 429
with its code. The deletion of `@Cache.Delete` and `@Cache.DeleteGroups` runs
after the method, and its error goes up too: the write stays, and the answer is
a 500.

A table that is missing is no case either: `CacheModule`, `LockModule`,
`RateLimitModule` and `IdempotencyModule` read their own table at boot, and the
application does not start without it.

A test never simulates the outage of our infrastructure either: there is no
behavior to prove.

### Which mechanism, by the kind of call

The policy lives once per dependency (`RSL-1`), and where it lives depends on
how the process reaches the provider. Three kinds, three owners — never two
stacked on one call (`RSL-3`):

| The call | Owner of timeout, retry and breaker | Where it is configured | Example |
|---|---|---|---|
| HTTP to a provider | `@turystack/nestjs-http` — the client runs all three, plus its log line and metric | `HttpModule.forFeature('<provider>', { timeout, retry, circuitBreaker, idempotency })` in the adapter module (`07-adapters.md`) | Stripe's REST API, a translation provider, Open-Meteo; Meta's WhatsApp Cloud API inside `nestjs-notifications` (its timeout and circuit from the client, its retry per template — below) |
| A third party's SDK (not AWS) | `@turystack/nestjs-resilience` — `@Timeout`, `@Retry`, `@CircuitBreaker({ name })` on the adapter method; the circuit's state is of each process | the adapter class | an SDK over a socket, a vendor client that is no plain HTTP |
| An external provider through the AWS SDK — e-mail by SES | the SDK's own retry (`maxAttempts`, `retryMode`) and its timeouts (`requestHandler: { connectionTimeout, requestTimeout, throwOnRequestTimeout: true }`, SDK ≥ 3.910) | the client's construction, once | SES inside `nestjs-notifications` (3 attempts, `standard`, 5 s to connect, 10 s per attempt) |
| Our own infrastructure — Postgres, Redis, DynamoDB, SQS, EventBridge, S3, Lambda | nobody (`ARC-RES-9`) | nowhere: the client is built with its defaults | `S3Client`, `CacheModule`, `LockModule`, `DatabaseModule` |

- **The AWS SDK keeps its own retry.** It knows which of its errors are worth
  another attempt — throttling, transient, 5xx; never a `MessageRejected` —
  and spends a retry quota across the client. A `@Retry` around it multiplies
  the attempts (`RSL-3`); what it lacks by default is a bound per attempt, so
  the client is built with its timeouts (`ARC-RES-1`), as
  `nestjs-notifications` builds its SES client.
- **A `POST` with no idempotency key is a duplicate waiting to happen.** A
  retried `POST` that timed out after the provider accepted it runs twice. The
  HTTP client refuses to retry `POST` unless the provider takes an
  idempotency key (`idempotency: { header, auto }` — Stripe's
  `Idempotency-Key`) or the client says `retry.unsafe: true` on purpose.
  WhatsApp is the case to know: Meta's Cloud API takes no key and
  deduplicates nothing, so `nestjs-notifications` sends through its `nestjs-http`
  client with no retry of the client's own and decides per template
  (`delivery.retry`): `'safe'`, the default, retries in the call only what
  Meta never took (a connection that never opened, a `408`, a `429`, a
  rate-limit code) and leaves a timeout or a 5xx to the queue; `'unsafe'`
  retries those too, and is for a template whose duplicate is noise — a
  sign-in code, the same code twice — never for a payment confirmed or an
  order placed. SES's `SendEmail` takes no key either: the SDK's retry and
  the queue's redelivery may send an e-mail twice. The queue's redelivery
  runs the whole send again and carries that risk for every channel; choose
  `unsafe` only with that sentence written for the template at hand
  (`ARC-RES-4`).

### Mechanisms per rule

- **`ARC-RES-1` / RSL-1** — `@Timeout(ms)` on the adapter method that performs
  the call. Not on the use-case, not on the controller: those are boundaries
  around your own code, and a timeout there hides which dependency was slow.
- **`ARC-RES-3` / RSL-3** — `@Retry({ attempts: 3, backoff: 'exponential', baseDelay: 100, jitter: true, maxDelay: 5_000 })`
  on the same adapter method. The defaults already express the law; pass options
  when the provider's documented limits differ, not by taste.
- **`ARC-RES-2`** — the default `retryOn` retries only an `AppError` from 500 up
  (and a failure that is not an `AppError`), so every 4xx is refused. The law
  also counts 408 and 429 as transient: for a provider that throttles, pass a
  `retryOn` that accepts them. Override it for a provider that answers with a
  wrong status too, and say so in the argument.
- **`ARC-RES-6` / RSL-4** — `@CircuitBreaker({ name: 'stripe' })`. The `name` is
  the **dependency**, shared by every method that talks to it; leaving it to the
  default produces `ClassName.methodName`, which is one circuit per method and
  breaks `RSL-4`. `circuitState(name)` reports; `resetCircuits()` belongs to
  tests, never to request code.
- **HTTP provider** — when the adapter calls through `@turystack/nestjs-http`,
  the client already runs timeout, retry and one circuit per client: configure
  them in `HttpModule.forFeature` in the adapter module (`07-adapters.md`,
  ADP-4). The decorators above are for non-HTTP calls; stacking `@Retry` on an
  `HttpClient` call retries at two levels (`RSL-3`).

### Budget

Write the arithmetic before the decorators (`RSL-2`):

```text
HTTP request budget                    3000 ms
├── provider call        @Timeout(800)  ×3 attempts, backoff ≈ 100 + 200
│                                      ≈ 2700 ms worst case  ← already at the edge
└── own persistence                     the rest

→ either @Timeout(500) with 3 attempts, or 800 ms with 2. Both are decisions;
  neither is "whatever the default was".
```

The trap is silent: each part looks reasonable, the sum does not, and the
symptom is a gateway timeout that blames the wrong service.

### Shape

```typescript
@Injectable()
export class StripeAdapter implements PaymentPort {
  @CircuitBreaker({ name: 'stripe' })
  @Retry({ attempts: 3 })
  @Timeout(800)
  async charge(input: ChargeInput) {
    return this.client.charges.create(input)
  }
}
```

This is the SDK case (`this.client` is the Stripe SDK). Over an `HttpClient`
the same policy goes in `HttpModule.forFeature` — never stacked here (`RSL-3`).

The use-case injects `PaymentPort` and never knows any of it exists — which is
the point of `RSL-1` and of `ARC-LAY-8`.

### Degradation

`RSL-5` is written where the operation lives, not in the adapter:

| Operation | Dependency down | Decision |
|---|---|---|
| Show order detail | enrichment API | serve without it; the section renders its own error state (`ARC-ERR-8`) |
| Create charge | payment provider | fail; there is no partial charge |
| Send receipt | mail provider | queue the effect; the write already committed (`ARC-CON-1`) |

### ❌ Never do

```typescript
// ❌ [RSL-1] policy at the call site — the next caller invents its own
async execute(input: PayOrderInput) {
  return retry(() => this.stripe.charge(input), { attempts: 5 })
}

// ❌ [RSL-3] retry around a client that already retries — 3 × 3 = 9 calls
@Retry({ attempts: 3 })
async charge(input: ChargeInput) {
  return this.clientThatAlreadyRetries.charge(input)
}

// ❌ [RSL-4] one circuit per method — the provider takes N× the failing traffic
@CircuitBreaker() // defaults to StripeAdapter.charge
async charge() {}

@CircuitBreaker() // and a second, unrelated circuit for the same provider
async refund() {}

// ❌ [ARC-RES-1] a call leaving the process with no timeout at all
async charge(input: ChargeInput) {
  return this.client.charges.create(input)
}

// ❌ [ARC-RES-4] retrying a non-idempotent effect — attempt 2 charges again
@Retry({ attempts: 3 })
async charge(input: ChargeInput) { /* no idempotency key */ }

// ❌ [ARC-RES-8] swallowing the failure into a shape the caller cannot tell apart
catch { return null } // "no data" and "the provider is down" are not the same

// ❌ [ARC-RES-9] handling an outage of our own infrastructure
await this.cacheService.set(key, quote).catch(() => undefined)
```

# Idempotency

**Concept.** The constitution assumes duplicate delivery everywhere. This
section answers the two questions that follow in a Turystack backend: **which
fact becomes the key**, and **what a repeat is supposed to return** — because a
queue handler and an HTTP caller want opposite answers.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> `@turystack/nestjs-idempotency`. The split, `XXX-n` versus `XXX-Ln`, and why
> an `ARC-…` law is cited and never restated: `turystack-backend-pattern` ›
> *How a section is written*.

---

**Rules defined here:** `IDP-1` · `IDP-2` · `IDP-3` · `IDP-4` · `IDP-5` ·
`IDP-6` — the law is the *Invariants* table below; every ❌ item cites the id it
violates.

## 🌐 Generic pattern (portable — stack-independent)

**IDP-1 — the key comes from the fact, and which fact depends on the entrypoint.**

`ARC-IDM-2` says the key is stable and born with the fact. In a backend there
are exactly three shapes of fact, and each one already carries its key:

```text
HTTP request      the caller's idempotency key      it owns the retry, so it owns the key
queue message     the envelope's identifier         the producer already named the fact
scheduled run     the window being processed        "invoices of 2026-08-15", not "now"
```

A scheduler that keys on the current instant has no key at all: two runs of the
same window are two different keys, which is exactly the duplicate the law was
meant to stop. **[IDP-1]**

**IDP-2 — a repeat returns what its caller can use.**

Someone waiting on a response needs the *same response*, or the retry looks like
a different outcome. Nothing is waiting on a queue handler, so recording that
the work happened is enough and storing the result is dead weight. Choosing
wrong is not a performance detail: replaying nothing to an HTTP caller turns a
successful retry into an empty success. **[IDP-2]**

**IDP-3 — the key outlives every redelivery that can reach it.**

The window a key is remembered for has to be longer than the longest retry of
whatever delivers the message. A key remembered for an hour, behind a queue that
dead-letters after a day, is a duplicate waiting for a slow incident. Payments
and webhooks are measured in days. **[IDP-3]**

**IDP-4 — the same key with different arguments is a bug, and it fails loudly.**

A retry repeats a request; it does not change it. When a key arrives a second
time carrying different input, something upstream reused a key it should not
have, and the safe answer is to refuse — never to run the new arguments, and
never to silently replay the old result as if it answered them. **[IDP-4]**

**IDP-5 — the guard and the key have different lifetimes on purpose.**

Two problems hide under one word. **Repetition** is a message arriving twice an
hour apart — solved by remembering the key. **Concurrency** is the same message
being processed twice *right now* — solved by a guard around the in-flight
execution. Giving the guard the key's lifetime blocks every legitimate retry
until it expires. **[IDP-5]**

**IDP-6 — the repeat is stopped by the library, never by the table.**

A message is stopped by `@turystack/nestjs-events`, a request by
`@turystack/nestjs-idempotency`. No column, unique constraint or query of the
product's table does it: `idempotency_key` on the order, `provider_event_id`
unique on the payment, a `findFirst` before the insert. Each of those solves one
half — the second write fails and the caller has no answer — in a way of its own,
and leaves a column of the transport in the model of the product. A uniqueness
that is a rule of the business stays, and it answers another question: "may two
of these exist?", not "did this arrive before?" (`ARC-IDM-6`). The
`<domain>_webhook` table is such a case: its row is the notification, and one
notification has one row (`ARC-DEL-10`). When the project
does not have the library and it cannot come in with this work, the risk is
written down as open; a key in the table does not close it. **[IDP-6]**

### Invariants (the law the gates enforce)

| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| IDP-1 | The key derives from the fact: caller key, envelope identifier or processed window — never the clock | constitutional | `grit:no-ambient-clock` | Mechanisms / ❌ |
| IDP-2 | A repeat replays the stored result when a caller waits, and skips when none does | constitutional | `manual` | Mechanisms |
| IDP-3 | The key's retention outlives the longest redelivery that can reach it | constitutional | `manual` | Lifetimes / ❌ |
| IDP-4 | Same key with different arguments is refused, never run and never silently replayed | constitutional | `gate:idempotency-fingerprint` | ❌ |
| IDP-5 | The in-flight guard and the remembered key have separate lifetimes | constitutional | `manual` | Lifetimes / ❌ |
| IDP-6 | A repeat is stopped by the library — a message by `nestjs-events`, a request by `nestjs-idempotency` — never by a column, a unique constraint or a query of the product's table; a uniqueness that is a rule of the business stays | constitutional | `manual` | Who stops the repeat / ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-IDM-1` | Every asynchronous operation assumes duplicate delivery. | `Serverless.create` deduplicates every delivery; the handler writes nothing for it (`08-background-handlers.md`) |
| `ARC-IDM-2` | The deduplication key is stable and comes from the fact. | `IDP-1` names the fact per entrypoint |
| `ARC-IDM-3` | The handler is commutative. | the transition reads current state; late messages cannot regress it |
| `ARC-IDM-4` | The transition is a function of `(state, event)`. | no branch reads arrival order or a counter |
| `ARC-IDM-5` | An event carries absolute state, never a delta. | published payloads state the result, not the change |
| `ARC-IDM-6` | A repeatable request carries an idempotency key when repeating it has an effect. | `@Idempotent` on the operation, or `IdempotencyService.run` (*Who stops the repeat*) |
| `ARC-IDM-7` | An operation with retry is idempotent. | pairs with `14-resilience.md` › `ARC-RES-4` |
| `ARC-DEL-5` | A failure is rethrown so the infrastructure retries. | the guard releases; the key is not burned by a failure |
| `ARC-TST-5` | A handler has a duplicate case **and** an out-of-order case. | both are required tests (`12-testing.md` › `TST-8`) |

---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack/nestjs-idempotency)

> Registration, storage and option defaults belong to the library's
> documentation. This section decides **who stops which repeat, and with what key**.

### Mechanisms per rule

- **`ARC-IDM-6` / IDP-1** — `@Idempotent(resolver, options)` on the operation.
  The resolver is where `IDP-1` becomes code: it reads the key out of the
  arguments (`(args) => args[0].idempotency_key`, `(args) => args[0].message_id`,
  `(args) => 'invoices:' + args[0].window`) and never out of the clock.
- **IDP-2** — `mode: 'replay'` when an HTTP caller is waiting for a body;
  `mode: 'skip'` for a queue handler, where the repeat resolving to `undefined`
  is the correct answer. `'replay'` is the default because the wrong default for
  a handler wastes storage, while the wrong default for a caller returns an
  empty success.
- **IDP-4** — the library fingerprints the arguments the key was first used
  with and refuses a mismatch. Do not defeat it by hashing only part of the
  input "to be lenient": leniency here means running someone else's payload
  under a key that already answered.
- **IDP-5** — `timeToLiveSeconds` remembers the key, `lockTimeToLiveMilliseconds` guards the in-flight run.
  Different problems, different lifetimes.
- Cross-cutting operations that are not a single method use
  `IdempotencyService.run` directly with the same key discipline.

### Who stops the repeat

| What repeats | What the project writes |
|---|---|
| An HTTP request whose repeat causes harm: a sale, a charge, something sent | `@Idempotent` on the operation, keyed by the caller's `Idempotency-Key` with the tenant in it, `mode: 'replay'` |
| A provider's webhook | the route verifies the signature, inserts the row of `<domain>_webhook` and publishes its event in one `@Transactional()`; a resend finds its row and publishes nothing; the consumer does the work (`ARC-DEL-10`, `08-background-handlers.md`) |
| An event, a file, a routine's run, a table's change | nothing: `Serverless.create` deduplicates it (`08-background-handlers.md`) |
| An effect to the outside from a stream handler | `IdempotencyService.run` keyed by the change (`DST-2`) |
| A call to a provider that takes a key | the client's `idempotency: { header, auto }` (`14-resilience.md`): there the provider stops it |

A webhook answers as soon as the row and its event are committed. The row says
whether the notification was processed, how many times it was tried and what
failed last; the schedule that asks again reads it
(`turystack-modeling-pattern` › `BIL-16`).

`IdempotencyModule` is registered once, at the root of the API. Its store is
**DynamoDB**, the default: a conditional claim with a lease, on a table of its
own. `memory` is for unit tests. `adapter: 'redis'` brings Redis with it, and so
a person's ok (`turystack-harness` › `HRN-54`).

```typescript
IdempotencyModule.register((config) => ({
  dynamodb: { tablePrefix: config.get('DYNAMODB_TABLE_PREFIX') }, // dev-acme- → dev-acme-idempotent-requests
}))
```

There are two tables, and they never mix:

| Table | Whose | What it remembers |
|---|---|---|
| `<stage>-<project>-idempotent-requests` | `IdempotencyModule`, the API | the requests already answered |
| `<stage>-<project>-idempotency-table` | `nestjs-events`, the workers | the messages each consumer already ran |

Each has one owner. The workers' stack creates the second one. The first is in
`packages/database/dynamodb.config.ts`, from `IDEMPOTENCY_TABLE` of
`@turystack/nestjs-idempotency/table`, and `database:migrate:dynamodb` creates
it. The cache, the lock and the rate limit do
the same, each with its own `/table`: one table per library.

The record lives beside the write, not inside it. A process that dies between the
two leaves the key free once its lease ends, and the retry runs again: keep the
operation one transaction, and call a provider with the provider's own key.

### Lifetimes

The three numbers have three different jobs, and two of them are not in the same
unit — read them carefully, because the mistake compiles:

| Option | Unit | Answers | Sized by |
|---|---|---|---|
| `timeToLiveSeconds` | **seconds** | how long a repeat is recognized | the longest redelivery upstream (`IDP-3`) |
| `lockTimeToLiveMilliseconds` | **milliseconds** | how long a crashed process blocks others | one execution, plus margin |
| `waitTimeout` | **milliseconds** | how long a concurrent caller waits in line | the caller's remaining budget (`14-resilience.md` › `RSL-2`) |

```text
❌  timeToLiveSeconds: 3_600                    an hour, behind a queue that dead-letters after a day
✅  timeToLiveSeconds: 259_200                  three days, outliving the queue's own policy

❌  lockTimeToLiveMilliseconds: 86_400_000      a crashed process blocks the key for a day
✅  lockTimeToLiveMilliseconds: 30_000          long enough for one execution to finish
```

### Shape

```typescript
@Idempotent(
  (args: [PlaceOrderInput]) => `${args[0].organization_id}:${args[0].idempotency_key}`,
  { mode: 'replay', timeToLiveSeconds: toWholeSeconds(days(1)) },
)
@Transactional()
async execute(input: PlaceOrderInput) {
  return this.orderRepository.insert({ organization_id: input.organization_id, total: input.total })
}
```

### ❌ Never do

```typescript
// ❌ [IDP-1] the clock as a key — two runs of the same window are two keys
@Idempotent(() => `payout:${Date.now()}`)

// ❌ [IDP-1, ARC-TOP-7] a scheduled run keyed on "now" instead of on its window
async execute() { await this.settle(new Date()) }

// ❌ [IDP-2] a queue handler storing a result nobody will ever read back
@Idempotent(resolver, { mode: 'replay' }) // no caller is waiting

// ❌ [IDP-3] a key that expires before the delivery that repeats it
@Idempotent(resolver, { timeToLiveSeconds: 60 })

// ❌ [IDP-4] weakening the fingerprint so a mismatched retry "just works"
@Idempotent((args) => args[0].key, { /* then ignoring the payload difference */ })

// ❌ [IDP-6] the key as a column of the row, and its unique constraint as the guard
schema.unique('order_idempotency_key').on(table.organization_id, table.idempotency_key)

// ❌ [IDP-6] making the operation idempotent by checking first, then writing
const existingPayment = await this.paymentRepository.findFirst({ where: (fields, { eq }) => eq(fields.key, key) }) // two callers both find nothing
if (!existingPayment) { await this.paymentRepository.insert(input) } // and both create

// ❌ the table of the events under the requests: one table per library
IdempotencyModule.register((config) => ({ dynamodb: { tableName: config.get('IDEMPOTENCY_TABLE_NAME') } }))

// ❌ [ARC-DEL-5] catching the failure so the message is never redelivered —
//    the key is burned and the work never happened
try { await this.charge(input) } catch { return }
```

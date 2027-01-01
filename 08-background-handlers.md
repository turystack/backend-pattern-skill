# Background Handlers

**Concept.** A consumer, a queue handler and a scheduled job are delivery
boundaries, just like a controller. They translate the envelope they receive,
validate the input, delegate to a use-case and let the infrastructure decide
retry and dead-letter.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an `ARC-…` law is
> cited and never restated: `turystack-backend-pattern` › *How a section is
> written*. This section is thin on purpose: almost everything a background
> handler must obey is already constitutional, because "the message arrives
> twice, out of order, and may fail" is not a framework detail.

---

**Rules defined here:** `BGH-2` · `BGH-6` · `BGH-7` · `BGH-8` · `DST-1` · `DST-2` · `DST-3` ·
`DST-L1` · `DST-L2` — the law is the *Invariants* table below; every ❌ item
cites the id it violates.

**Retired ids:** `BGH-1` · `BGH-3` · `BGH-4` · `BGH-5` — retired, not
renumbered. A review or commit citing one points at a rule that no longer
exists; the number is never reused.

## 🌐 Generic pattern (portable — stack-independent)

### Invariants (the law the gates enforce)

| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| BGH-2 | The schema validates the payload at the boundary, before any effect — declared on the `@Handler`, parsed by the lib, never again by the handler | constitutional | `gate:handler-schema` · `manual` | the gate asks the parse only of a handler that declares no schema; a reparse inside a declaring handler is review / ❌ |
| BGH-6 | A handler owns no cadence: the schedule is the infrastructure rule that invokes it, never a cron, a timer or a loop in the code | constitutional | `grit:no-background-loop` | Background work is its own app / ❌ |
| BGH-7 | Every handler of the workers app imports the app's one module, `AppWorkersModule` (`workers.module.ts`) — config, logger, context, publisher, database — and registers only its own operations; it registers no library a second time | constitutional | `gate:workers-one-module` | Shape example / ❌ |
| BGH-8 | An event goes from the bus straight to its function; a queue stands between them only when the work needs what a queue gives — strong guarantee of processing, fine control of retry, isolation, or high and steady throughput | constitutional | `manual` · `gate:webhook-queue` | the gate holds a provider's webhook to its queue; the other reasons are review / Bus or queue / ❌ |
| DST-1 | A table's change stream is read only by its own domain; another domain reacts to a domain event, and work on a clock is a schedule | constitutional | `manual` | DynamoDB Streams / ❌ |
| DST-2 | A stream handler is idempotent: a state write is keyed by the item, an external effect goes through the idempotency lib keyed by the change's `sequence` | constitutional | `gate:stream-handler-idempotent` · `manual` | the gate reads the handler class; a use-case it calls is reviewed by hand / ❌ |
| DST-3 | A stream handler reads the normalized change, never the database's record format | constitutional | `manual` | DynamoDB Streams / ❌ |
| DST-L1 | At most two `dynamodb-stream` handlers per table; further consumers react to a relay's EventBridge event | stack lint | `manual` | `nestjs-events generate --check` fails a third / ❌ |
| DST-L2 | A DynamoDB delete is real: no soft delete, the handler branches on `deleted.reason` (`removed` \| `expired`) | stack lint | `manual` | `nestjs-database` refuses `softDelete` on a DynamoDB table / ❌ |

Ids are stable across versions; a gap is a law that moved to the constitution.

**Why BGH-2 exists separately from the controller's schema.** A queue payload
looks trustworthy because it came from inside the system, and that is exactly
why it is not: it was serialized by an older deploy, replayed from a dead-letter
queue, or hand-published during an incident. The envelope proves delivery, never
shape.

**Where the parse happens.** The boundary is the declaration, the same way a
controller's request schema is: the handler names the schema its payload must
satisfy, and the delivery library parses every record by it before the handler
runs — a record that fails it never reaches the handler and is retried, then
dead-lettered. The handler receives the parsed value and never parses it again:
a second parse runs every default and transform twice. Only a handler that
declares no schema parses in its own code.

**Bus or queue (BGH-8).** The bus is the default, for most events of the system:
what is not critical. A queue is chosen for a reason, one of these four:

| The work needs | Example |
|---|---|
| A strong guarantee of processing: money, or an effect nobody would notice missing | charge an invoice, refund a payment, cancel a mandate |
| Fine control of retry and dead letter: more attempts, or spread over a longer time, than the bus gives | a provider's webhook (`ARC-DEL-10`), which must outlast the provider's outage |
| Isolation: its backlog must not slow the others, nor theirs slow it | one queue for the notifications; a cap on concurrent calls to a provider |
| High and steady throughput: a burst absorbed, records worked in batches | the audit trail, which receives every event |

"It may fail" is not a reason: a function the bus invokes is retried too, and
what still fails waits in its own dead-letter queue, with the same alarm. The
queue has a price the bus has not — it is polled all day, empty or not, and the
account pays for each poll.

**Stream, event or schedule (DST-1).** Three triggers, three questions:

| Trigger | Answers | Reach |
|---|---|---|
| Change stream | "this row changed" — every write, even one no use-case announced | one table, its own domain |
| Domain event | "this fact happened" — a contract other domains subscribe to | any domain |
| Schedule | "it is time" | no write behind it |

A stream couples the reader to a table's shape, which is the domain's private
detail (`ARC-LAY-4`): another domain that reads it breaks on a column rename.
So the stream stays home — a search index, a projection, a counter — and
whatever another domain must know leaves as a domain event.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-DEL-1` | The delivery boundary is thin. | the handler validates, delegates, returns |
| `ARC-DEL-3` | The scheduler discovers and distributes. | the `@Handler('schedule')` app publishes work; it does not process the batch |
| `ARC-DEL-4` | One item's failure does not stop the rest. | per-item error handling inside the batch |
| `ARC-DEL-5` | A failure is rethrown so the infra can retry and dead-letter. | throw out of `execute`; never catch-and-return |
| `ARC-DEL-6` | A batch uses bounded concurrency and an explicit failure policy. | bounded fan-out, never a raw `Promise.all` over a dynamic list |
| `ARC-DEL-10` | A provider's webhook runs on the queue; a schedule is only the fallback. | an `eventbridge-sqs` handler processes, a `schedule` handler publishes the same event again (*A provider's webhook*) |
| `ARC-DEL-7` | Overlapping scheduled execution is a decision. | when overlap must not happen: a run that fits one transaction with no external call tries `tryAdvisoryLock('<handler name>')` (`@turystack/nestjs-database/postgresql`) first in its `@Transactional()` use-case and returns on `false`; a run that calls a provider, sends a message or works a batch claims a lease row (`locked_until`) in a short transaction of its own, or claims each item with `FOR UPDATE SKIP LOCKED` — never one long transaction around the external calls (`ARC-CON-3`) (`05-repositories.md` › *Advisory lock*); `@turystack/nestjs-lock` only when what the runs compete for is outside the database (`ARC-CON-12`) |
| `ARC-IDM-1` | Duplicate delivery is assumed. | `Serverless.create` deduplicates every delivery before `execute` runs (below), and nothing in the project does it again: no key column, no unique constraint, no query before the write (`IDP-6`) |
| `ARC-IDM-3` | The handler is commutative: an old message after a new one does not corrupt state. | transition decided from `(state, event)`, never from arrival order |
| `ARC-CON-5` | An event is recorded with the write and delivered after the commit, at least once. | publish inside the use-case; the outbox and the consumer's deduplication are the libraries' |

---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack)

### Background work is its own app

There is one answer, and it is an app in `apps/`. Reacting to an event and
running on a schedule are deliveries, and a delivery that runs inside the API
shares its deploy, its scaling and its failure mode — which is the definition
`ARC-TOP-1` uses to say it should have been its own.

- A handler is an isolated delivery point and uses `@Handler` from
  `@turystack/nestjs-events/workers`, importing the app's one shared
  `AppWorkersModule` (`apps/workers/src/workers.module.ts`, `BGH-7`).
- It is one file, `apps/workers/src/domains/<domain>/consumers/<name>.handler.ts`
  when it reacts (an event, a file, a table's change) or
  `apps/workers/src/domains/<domain>/schedulers/<name>.handler.ts` when a
  schedule invokes it, `<domain>` the package it delivers: the `@Handler`
  class, its Nest module and `export const handler = Serverless.create(...)` —
  a library's consumer sits directly under its own folder:
  `src/notifications/send-notification.handler.ts`,
  `src/database-translation/translate-content.handler.ts` (`PRJ-16`). Its E2E
  mirrors the path, `apps/workers/e2e/domains/<domain>/consumers/<name>.e2e.test.ts`
  (`TST-8`), and it has no unit test: it holds no logic, and the use-case it
  calls has the unit and database cases.
- A consumer exists for a reason: another domain reacts to the fact, an
  external effect is slow or retried, or one fact fans out to a batch
  (`ARC-CON-13`). A step of the same domain is an orchestrator, not a consumer.
- A consumer that wants only some events of a type declares `where` on its
  `@Handler` — `{ event: InvoicePaid, where: { intent: ['shipping_label'] } }` —
  and the bus drops the rest; `execute` holds no `if (…) return` for it
  (`EVT-15`, `09-events.md` › Scenario 5).
- It calls the use-case with its reader: a handler has no session, so it
  passes `{ reader: systemReader() }` (`@turystack/nestjs-context`) in the options of an operation over
  a table with readers (`UC-14`, `REP-13`).
- Its `<name>` is its intent in kebab-case, at most 25 characters, and its
  AWS names carry its domain's 3-letter code:
  `<stage>-<project>-<dom>-<name>-fn | -q | -dlq | -rule | -sch`, the code
  from the root `package.json` › `turystack.domainCodes` (`ntf` and `trl` for
  the library consumers) — `mariaeduarda-acme-bil-expire-checkout-sessions-sch`
  (`PRJ-17`). The whole app runs as one role,
  `<stage>-<project>-workers-role`.
- It imports operations from the domain packages it delivers — `@acme/order`,
  not a copy — and registers only the provider closure that handler needs.
- It owns its `config.schema.ts`; it does not read `process.env` inside the
  handler. That schema is what the deploy gives the functions: a name it does
  not declare never reaches them, one it requires must be in the stage's SSM,
  and one that may be absent there is `.optional()`.
- It calls the same use-case a route would call. The delivery point changed;
  the operation did not.
- **BGH-2** — the `@Handler` declares the payload's schema and
  `Serverless.create` parses each record by it before `execute`: `{ event }`
  hands the event's parsed payload (`EventPayload<typeof E>`), `{ events: [A, B] }`
  hands `{ name, data }` with `data` parsed by the schema of the event `name`
  names (`ReceivedEvent<typeof A | typeof B>`, narrowed by `name`), and
  `{ schema }` on `schedule`/`s3` hands the parsed value. `execute` is typed by
  that output and calls the use-case with it — no `.parse(` in the handler. A
  schedule whose payload the handler does not read takes no parameter. Only a
  handler that declares none of the three (`{ allEvents }`, a bare `schedule`)
  parses in its own code; `gate:handler-schema` reads the `@Handler` options
  and asks the parse only of that one. A `dynamodb-stream` handler and a
  library's handler (`extends NotificationHandler`, `AuditTrailHandler`) are
  checked by the lib too.

**A schedule is infrastructure, not code.** The cron expression is deploy-only:
it sits in the third `@Handler('schedule', ..., { trigger: { schedule } })`
argument, which generates the EventBridge Scheduler that invokes the function.
No runtime code holds a cron string, and nothing keeps a timer alive: `ARC-TOP-5` — a short-lived process freezes after
responding, so a loop started in one dies mid-batch.

The decorators, supported adapters, envelopes and retry options belong to the
`@turystack/nestjs-events` documentation.

### Bus or queue (`BGH-8`)

| | `@Handler('eventbridge')` — the default | `@Handler('eventbridge-sqs')` — with a reason |
|---|---|---|
| Path | bus rule → function | bus rule → queue → function |
| A failure | 3 attempts in a few minutes, then the DLQ; not configurable | `queue.maxReceive` attempts, one per `queue.visibilityTimeout`, then the DLQ |
| Batch | one event per invocation | up to `queue.batchSize`; only the failed records come back |
| Concurrency | the account's | `queue.maxConcurrency` caps it |
| With nothing to do | costs nothing | about 20 thousand polls a day for each queue |

Both deduplicate, filter with `where` and accept `{ event }` and `{ events }`.
The class name and the file stay the same when a handler changes from one to the
other: only the source does.

```typescript
// ✅ nobody is harmed if it runs a minute later: the bus
@Handler('eventbridge', { event: EventCanceled })

// ✅ money: the queue
@Handler('eventbridge-sqs', { event: PaymentRefundRequested })

// ✅ a provider with a limit of simultaneous calls: the queue, capped
@Handler('eventbridge-sqs', { event: TranslationRequested }, { queue: { maxConcurrency: 5 } })

// ❌ [BGH-8] a queue for an ordinary reaction
@Handler('eventbridge-sqs', { event: EventCanceled })
```

### Every delivery runs once — the library's, not the handler's

`Serverless.create` deduplicates every record of an `eventbridge`,
`eventbridge-sqs`, `schedule`, `s3` and `dynamodb-stream` handler before
`execute` sees it, through `@turystack/nestjs-idempotency` on the stage's
DynamoDB table (`<stage>-<project>-idempotency-table`, which the workers stack
creates and injects as `IDEMPOTENCY_TABLE_NAME`; `nestjs-events local` creates
it on Floci; a test runner gets memory). The key is
`<Handler>:<event name>:<identifier>` for a published event (`EVT-7`),
`<Handler>:schedule:<execution id>`, `<Handler>:dynamodb-stream:<table>:<sequence>`
(`DST-2`) and `<Handler>:s3:<event id>`, `<Handler>` the function's name (`<stage>-<project>-<dom>-<handler>-fn`) — each handler its own, so two
consumers of one event both run. The claim is leased for the invocation's
remaining time plus 5 seconds (a crashed attempt's key frees just after its
deadline; a redelivery before that fails as in flight and is retried or parked
by its source), a failure releases it (the retry runs), a success is remembered 7
days; a duplicate still in flight elsewhere fails its record, which the queue
retries after it. Partial batch failures keep working: a duplicate is a record
that succeeded. The handler writes nothing for this, and neither does the
use-case it calls: a unique constraint that answers "did this arrive before?" is
the violation (`IDP-6`).

Turning it off is a decision stated on the handler, with its reason:

```typescript
@Handler(
  'schedule',
  { deduplication: { disabled: 'recomputes absolute totals; a repeat writes the same rows' } },
  { trigger: { schedule: 'rate(1 hour)' } },
)
```

An empty reason does not boot. Deduplication removes the duplicate, not the
reordering: the handler stays commutative (`ARC-IDM-3`).

### Shape example

```typescript
// apps/workers/src/domains/billing/consumers/confirm-payment.handler.ts
@Handler('eventbridge-sqs', { event: PaymentRequested })
class ConfirmPaymentHandler {
  constructor(
    private readonly confirmPaymentUseCase: ConfirmPaymentUseCase,
  ) {}

  async execute(input: PaymentRequested) {
    return this.confirmPaymentUseCase.execute(input)
  }
}

@Module({
  imports: [
    AppWorkersModule, // config, logger, context, publisher, database — once for the app
  ],
  providers: [ConfirmPaymentHandler, ConfirmPaymentUseCase],
})
class ConfirmPaymentModule {}

export const handler = Serverless.create(ConfirmPaymentModule)
```

`execute(event, envelope)` receives the envelope second, for a handler that
needs what is around the payload: who acted, when it was published.

**The bundle holds what the handler runs.** One Lambda per handler means its
size is its cold start, and three things decide it:

- A handler that only sends imports `NotificationsSenderModule`
  (`@turystack/nestjs-notifications`), never `NotificationsModule`: the
  templates, the renderer and the provider's SDK belong to
  `SendNotificationHandler` alone.
- The domain packages declare `"sideEffects": false`, so an operation nobody
  imports leaves the bundle.
- `nestjs-events size` lists each bundle, fails above the limit and fails when
  the e-mail renderer reached a handler that does not deliver. The pipeline
  runs it after the build.

### A provider's webhook

The route stores and publishes, the consumer processes, the schedule only asks
again (`ARC-DEL-10`). Three operations of the domain, none of them long:

```typescript
// ✅ the route's operation, after the port verified the signature. A resend that
//    breaks the unique of (provider, provider_event_id) is answered with its row
@Transactional()
private async insert(input: RecordOrderWebhookInput) {
  const orderWebhookCreated = await this.orderWebhookRepository.insert({ ...input, status: 'received' })

  this.publisherService.publish(OrderWebhookProcessingRequested, {
    identifier: eventIdentifier(orderWebhookCreated.order_webhook_id),
    order_webhook_id: orderWebhookCreated.order_webhook_id,
  })

  return orderWebhookCreated
}

// ✅ the consumer: 'eventbridge-sqs' gives the redelivery and the dead letter
@Handler('eventbridge-sqs', { event: OrderWebhookProcessingRequested }, { queue: { maxReceive: 8 } })
class ProcessOrderWebhookHandler {
  execute = (input: EventPayload<typeof OrderWebhookProcessingRequested>) =>
    this.processOrderWebhookOrchestrator.execute(input) // on failure: marks the row `failed`, rethrows
}

// ✅ the schedule's operation: reads what stood still, publishes, writes nothing
for (const orderWebhook of stalled) {
  this.publisherService.publish(OrderWebhookProcessingRequested, {
    // a new request, not a repeat
    identifier: eventIdentifier(orderWebhook.order_webhook_id, orderWebhook.attempts),
    order_webhook_id: orderWebhook.order_webhook_id,
  })
}
```

"Stood still" is longer than all the queue's deliveries together, so the
schedule never competes with a delivery in flight. A row stops being asked again
at a maximum number of attempts, and stays `failed` for a person to see.

### DynamoDB Streams

`@Handler('dynamodb-stream', { table })` runs on every write of a DynamoDB
table, delivered at least once, in order per key (`ARC-IDM-1`). Options,
`TableChange` fields and the generated infra: `@turystack/nestjs-events`
› *dynamodb-stream*. The generated project has no DynamoDB table: a project
adds the engine with `turystack add dynamodb` (the compose service, the
`DYNAMODB_ENDPOINT`, the pipeline service and the adapter), and only then
does a stream handler exist.

```typescript
@Handler('dynamodb-stream', { table: tables.order }, { changes: ['created', 'updated'] })
export class IndexOrderHandler {
  constructor(
    private readonly indexOrderUseCase: IndexOrderUseCase,
  ) {}

  execute = async (change: TableChange<Order>) =>
    this.indexOrderUseCase.execute(change) // keyed by change.key: a replay rewrites the same document
}
```

- **DST-2** — a write keyed by `change.key` is idempotent by itself. An
  external effect (`HttpClient`, `fetch` with a write method,
  `NotificationService.send`, `RealtimeService.publish`,
  `PublisherService.publish`, a `StorageService` write, an AWS SDK `send` of an
  SES/SNS/SQS/EventBridge command) runs inside `IdempotencyService.run` keyed
  by `change.sequence` — or a key computed from the change, never
  `randomUUID()` or the clock — or in a method decorated with `@Idempotent`
  (`@turystack/nestjs-idempotency`). `gate:stream-handler-idempotent` reads the
  stream handler's own class, each `@Handler` judged on its own; it cannot
  follow the call into a use-case, so an effect there is the `manual` half of
  the binding — review it as if it sat in the handler.
- **DST-3** — the handler takes `TableChange<T>`: `before`/`after` already
  unmarshalled and checked, `changed` listing the fields that moved. It never
  touches `INSERT`/`MODIFY`/`REMOVE`, `AttributeValue` or `userIdentity`. The
  lib's check against the table is `BGH-2` for a stream: the handler does not
  parse again.
- **DST-L1** — AWS allows two readers per stream. A third consumer means one
  relay handler republishes each change with `PublisherService`, and the rest
  are `eventbridge` handlers of that event. The publish is an external effect,
  so the relay runs it inside `IdempotencyService.run(change.sequence, …)`
  (`DST-2`) — a retried invocation never publishes the same change twice.
- **DST-L2** — `deleted` is the only delete: `reason: 'expired'` is a TTL,
  `'removed'` the app's. Registering `softDelete` on a DynamoDB table fails
  the type check and throws when the repository is built.
- The first failed record stops the batch and the shard retries from it —
  with `ReportBatchItemFailures` the records before it are not replayed — 3
  attempts, 1 hour at most, then the on-failure queue (`ARC-DEL-5`).
  Duplicates come from an invocation that errors or times out as a whole, and
  from a bisected retry.

### ❌ Never do

- `[ARC-DEL-1]` Copying a use-case rule into the handler.
- `[ARC-DEL-1]` Injecting a table's repository (`@InjectRepository`) or `DatabaseService` — the handler calls the use-case that owns the read or the write.
- `[ARC-DEL-10]` Processing a provider's webhook in the route, or in the schedule that sweeps the stalled ones.
- `[ARC-DEL-5]` Catching an error and returning success/null — the retry and the dead-letter queue never fire.
- `[ARC-DEL-6]` Running an unbounded `Promise.all` over a dynamic batch.
- `[ARC-LAY-8]` Inventing a wrapper around a queue, schedule, lock or logger the lib already provides.
- `[EVT-15]` Skipping in `execute` the events of a type the handler does not want — `if (invoice.intent !== 'shipping_label') return` — instead of `where` on its `@Handler`.
- `[PRJ-16]` A handler straight in `src/domains/<domain>/`, or a scheduler under `consumers/` — a reaction is under `consumers/`, a schedule under `schedulers/`.
- `[BGH-2]` Trusting the payload because it came from inside the system — a `@Handler` with no `schema`, `event` or `events` that never parses.
- `[BGH-2]` Parsing again in `execute` what the `@Handler` declared (`Event.schema.parse(event)`, a `received.data` parsed by name), or typing `execute` as `unknown` / `{ data: unknown }` — the lib already parsed it, and a transform would run twice.
- `[BGH-7]` Registering the publisher, the database or the logger in a handler's own module — `AppWorkersModule` did it.
- `[BGH-8]` A queue by habit — `eventbridge-sqs` on an event that is not money, not a provider's webhook, and needs no batch, no cap and no longer retry.
- `[BGH-6]` Giving a handler its own cadence — a cron string, a `setInterval`, a loop that waits for the next tick. The schedule belongs to the rule that invokes the function, where the deployment can see it.
- `[ARC-IDM-1]` Assuming the message arrives exactly once.
- `[IDP-6]` A `fact_reference` or a `provider_event_id` under a unique constraint so a redelivery fails the insert — the library already stopped it.
- `[DST-1]` Reading another domain's table stream, or using a stream as a clock.
- `[DST-2]` Calling an HTTP client, `NotificationService.send`, `PublisherService.publish` or a `StorageService` write from a stream handler outside `@turystack/nestjs-idempotency` — a retried invocation repeats the effect.
- `[DST-3]` Reading `NewImage`, `AttributeValue` or `eventName` in a handler instead of `TableChange<T>`.
- `[DST-L1]` A third `dynamodb-stream` handler on one table.
- `[DST-L2]` A `deleted_at` flag on a DynamoDB item, or treating a TTL expiry as the user's delete.

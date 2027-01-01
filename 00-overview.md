# Backend Engineering Standards

> **Purpose.** This skill defines **how the Turystack backend writes** what the
> constitution decides. `turystack-architecture-pattern` is a prerequisite: the
> law lives there, the mechanism lives here. The `@turystack/*` libraries are
> the source of truth for setup, options, decorators and public API.
>
> A law written in the constitution is **never rewritten here** — this skill
> cites the id (`ARC-n`, `LAY-n`, `CON-n`…) and shows the NestJS expression.

**Rules defined here:** none — every rule this file states is defined
elsewhere and cited by id.

## Where things live

There is one shape, so there is nothing to detect before writing code:

| | Lives in |
|---|---|
| A domain | `domains/<name>/src/` — one package, `@acme/<name>` |
| The error catalogue | `domains/<name>/src/support/<name>.exceptions.ts` — published by that domain |
| Persistence | `packages/database` — `@acme/database` |
| Which rows each reader sees | `domains/<domain>/src/database.readers.ts` — `defineReaders(<table>, { … })` per table more than one audience reads, registered by the domain in `database.tables.ts` (`REP-13`) |
| HTTP | `apps/<api>/src/controllers/<audience>/<domain>/<resource>/` — the controller and its route contract |
| The API's E2E | `apps/<api>/e2e/<audience>/<domain>/<resource>.e2e.test.ts`, outside `src`; helpers in `e2e/support/` |
| An operation | `domains/<name>/src/use-cases/<context>/<operation>/`, or `orchestrators/<context>/<operation>/` when it composes the domain's own |
| An action that crosses domains | `domains/~orchestration/src/flows/<context>/<operation>/<operation>.flow.ts` — `@acme/orchestration`; the piece two flows share is `steps/<context>/<operation>/<operation>.step.ts` (`04-use-cases.md` › *Flows and steps*). It is no domain: no table, entity, port or rule |
| A domain constant | `domains/<name>/src/entities/<entity>/<entity>.constants.ts` |
| A port (a provider outside the system no lib covers, never another domain) | `domains/<name>/src/ports/<port>/<port>.port.ts` — the interface and its `Symbol`, with `<port>.types.ts` beside it in the port's own folder |
| An adapter | `domains/<name>/src/adapters/<adapter>/` of the domain owning the port — `<adapter>.module.ts`, `<provider>/<provider>.adapter.ts` (`07-adapters.md`); configured by the apps through `<Domain>Module.registerAsync`, never in an app |
| A domain's tables and relations | `packages/database/src/schema/<domain>.ts`, joined in `schema/database.ts` (`01-project-structure.md` › *The database package*) |
| A column's closed set | `packages/database/src/schema/<domain>.enums.ts` |
| A notification the domain sends (in-app, e-mail, WhatsApp, push, realtime) | `domains/<name>/src/notifications/<name>.topic.ts` — `defineTopic`: its id, category, payload schema and the channels it goes out on, listed by `<name>.topics.ts`; the use-case imports it and calls `notificationService.send(topic, { identifier, payload, … })` with what the topic's `recipients` form asks (`EVT-11`), never awaited, and `apps/workers`' `SendNotificationHandler` (`notifications/`, the lib's `NotificationHandler`) on its queue delivers it (`EVT-4`) |
| An e-mail or WhatsApp template a topic goes out with | `domains/<domain>/src/notifications/emails/<name>.email.tsx` (`defineEmail`) and `domains/<domain>/src/notifications/whatsapp/<name>.whatsapp.ts` (`defineWhatsApp`; a sign-in code is `defineWhatsAppAuthentication`) — beside the topics of the domain that sends them, each with its render test (`PRJ-15`); only the topic imports them, and no domain imports another's. WhatsApp stays in the local inbox while `WHATSAPP_DELIVERY` is `local`, the default (`EVT-4`) |
| An alert — what is open to do right now | `domains/<domain>/src/notifications/alerts/<name>.alert.ts` — `defineNotificationAlert({ id, category, audience, level, variables, permission?, action? })`, listed by the domain's one source (`<domain>.alerts.ts`, `defineNotificationAlertSource({ alerts, query })`) for `NotificationsModule.forRoot({ alertSources })` and served by the lib's `GET /notification-alerts`; always calculated by the source's one SQL statement, never stored — no alert table, no event, no `notification` domain (`PRJ-15`) |
| An event the domain publishes | `domains/<name>/src/entities/<aggregate>/<aggregate>.event.ts` — `defineEvent('<domain>.<entity>_<past>', …)`, re-exported by `packages/events` (`EVT-1`, `EVT-9`) |
| Events | `apps/workers/src/domains/<domain>/consumers/<name>.handler.ts`, with `@Handler('eventbridge', { event, where? })`, or `@Handler('eventbridge-sqs', { event, where? })` when the work needs a queue (`BGH-8`) — `event` from `defineEvent`, `where` the bus filter on its payload (`EVT-15`) |
| Schedule | `apps/workers/src/domains/<domain>/schedulers/<name>.handler.ts`, with `@Handler('schedule', ..., { trigger: { schedule } })` — the cron is the rule, not code |
| Files | `apps/workers/src/domains/<domain>/consumers/`, with `@Handler('s3', ..., { trigger: { path } })` — a file saved under a path of the project bucket |
| Table changes | `apps/workers/src/domains/<domain>/consumers/`, with `@Handler('dynamodb-stream', { table })` — every write of one DynamoDB table of the same domain (`DST-1`), in a project that ran `turystack add dynamodb` |
| Workers config | `apps/workers/src/workers.module.ts` — one `WorkersModule.register({ adapter: 'aws', project, infra: { role: true, vpc: true, bucket } })` (`@turystack/nestjs-events/workers`) every handler imports |
| A search index | `domains/<name>/src/search/` — `defineIndex` (`@turystack/nestjs-search`); written by a workers handler, never the API (`16-search.md`) |
| Publishing | the API registers `PublisherModule.registerAsync` (`@turystack/nestjs-events/publisher`) once, in `modules/platform/` (`PRJ-23`) — always a bus: Floci's on a developer machine, AWS's on a stage; unit tests use `PublisherTestingModule` (`/testing`) |

Every workers handler but `dynamodb-stream` goes through EventBridge — a queue
only sits behind a rule, and S3 arrives through it too. Resources are named `<stage>-<project>-<name>`
— a handler's `<stage>-<project>-<dom>-<handler>-<type>`, `<dom>` its domain's 3-letter code (`PRJ-17`) —
and SSM values live at `/<stage>/<project>/<KEY>`.

Use-cases, entities and domain rules never move. Only the delivery point and the
dependency registration change, which is `ARC-TOP-2` restated in this stack.

## Mental model

```mermaid
flowchart LR
  Schema --> Entity --> Tables[Table registration] --> UseCase --> Controller
  UseCase --> Orchestrator --> Controller
  UseCase --> Flow --> Controller
  Orchestrator --> Flow
  Event[Events] -. reaction .-> UseCase
  Adapter[Adapters] -. external I/O .-> UseCase
```

- Schema is the source of truth for types.
- Entity protects business invariants.
- Table registration gives each table its entity and soft delete; the use-case injects the table's repository from the library, never a wrapper of its own.
- Use-case coordinates one operation, with one responsibility; it never calls another use-case.
- Orchestrator composes use-cases of its own domain; a flow composes operations of several domains, and a step is the piece two flows share. Reuse goes through them, never through a copied query.
- Controller/handler translates transport and delegates.
- Global libs are registered at the root and injected; never wrapped again.

## Validation ladder

The ladder comes from the constitution (`00-overview` › Validation ladder). Here
is where each rung lives in the backend, and the HTTP status the category
produces:

1. Input shape → route/handler schema (`400`).
2. Authentication and permission → guard (`401`/`403`).
3. Existence and ownership → use-case (`404` — a record of another
   organization is not found, indistinguishable from a missing one).
4. Business rule → entity (`409`).
5. Persistence and integration → the table's repository/lib/adapter.

## Global invariants — they lived here, they live in the constitution

These ten laws moved up to `turystack-architecture-pattern`: none of them is
backend-specific, and keeping them in both places guaranteed divergence.

| Was | Now | Law |
|---|---|---|
| BE-1 | `ARC-LAY-1` | A lower layer never imports an upper layer. |
| BE-2 | `ARC-LAY-4` | An action across domains is a flow calling each one's public operation; a read joins the other domain's rows and never writes them. |
| BE-3 | `ARC-DEL-1` | The delivery boundary is thin: it translates, validates shape, delegates. |
| BE-4 | `ARC-LAY-8` | Infra covered by a lib is used directly; it never gets a local wrapper. |
| BE-5 | `ARC-LAY-8` | A provider outside the system without a lib sits behind a port of the domain that needs it, its adapter in that domain. |
| BE-6 | `ARC-TOP-6` | Config validated at boot; no `process.env` in application code. |
| BE-7 | `ARC-CON-1` | Every write declares its consistency strategy. |
| BE-8 | `ARC-ERR-7` | An error is never silent; logged once at the boundary and rethrown. |
| BE-9 | `ARC-SEC-1` | Scope comes from the authenticated context, never from a client field. |
| BE-10 | `PRJ-L1` | `@turystack/backend-config` is the source of lint, format and TypeScript. Stack lint, so it stayed in this skill (`01-project-structure.md`) instead of moving to the constitution. |

This table is a migration aid, not law. It exists so a review or a commit
written before the move still resolves, and it retires with the next major —
by then nothing should be citing a `BE-n` id.

Read the constitution before this skill. What follows here is **how the
Turystack backend expresses** those laws — and the decisions that exist only in
the backend.

## Non-automated conventions

- Full, domain-oriented names; no generic abbreviations.
- Early return; shallow nesting; no `else` after `return`/`throw`.
- `unknown` + narrowing; never `any` or a cast to hide an incompatibility.
- Independent operations in `Promise.all`; dynamic batch with limited concurrency.
- Named exports; a doc comment only on reusable code, at most a one-line why
  elsewhere, never a law id (`PRJ-13`); a blank line between class members and
  between import groups (`PRJ-14`).

## How to navigate

Read `01-project-structure.md` and then only the sections the task touches.
Setup and API details should be looked up in the documentation of the
corresponding library. Which library answers a need is the catalogue of
`turystack-harness` › `HRN-53`: opening it before writing infrastructure is what
keeps `ARC-LAY-8` from being broken by accident.

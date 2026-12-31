---
name: turystack-backend-pattern
description: "How a Turystack backend is written — project structure and domain boundaries, Zod schemas — the entity's in its domain, a route's beside its controller — NestJS controllers, use-cases and the orchestrators that compose them, persistence through the table's repository (soft delete, lists with findPage), full-text search indexes (when a list becomes a search, tenant, workers, reindex), entities, adapters, queue and scheduler handlers, domain events, the error catalogue, security and ACL, resilience, idempotency, tests and telemetry. Use it whenever you create, change or review backend code in a Turystack project: an endpoint or controller, a use-case or an operation that combines several, an entity guard, a query or a list endpoint, a migration, a consumer or cron job, a third-party integration, an error code, a permission or a test — including when the request sounds routine, like 'add a field', 'expose this data' or 'fix this validation', because those are the ones that quietly break a law. Read turystack-architecture-pattern first: it owns the law, this skill owns the mechanism and cites the law by ARC- id. For frontend code use turystack-frontend-pattern; the @turystack/* libraries own their setup and API docs."
---

# turystack-backend-pattern

Use this skill when creating, changing or reviewing backend application code.

## Prerequisite

`turystack-architecture-pattern` is the constitution and comes first. The law
lives there; this skill is how the backend expresses it. A constitutional law is
**never restated here** — it is cited by its id, which always starts with
`ARC-` (`ARC-LAY-4`, `ARC-CON-1`, `ARC-SEC-1`, `ARC-TST-3`…). When the two
disagree, the constitution wins.

Local ids (`PRJ`, `SCH`, `CTL`, `UC`, `REP`, `ENT`, `ADP`, `BGH`, `DST`, `EVT`, `ERR`,
`TST`, `TEL`, `RSL`, `IDP`, `SRC`) are scoped to this skill. The frontend skill has its own `ERR`,
`TST` and `TEL`, and the two never cross.

## How to use

1. Read *Where things live* in `00-overview.md`. There is one shape — a domain
   is a package, a delivery is an app — so nothing is detected, only located.
2. Read `01-project-structure.md`, and open the catalogue of libraries
   (`turystack-harness` › `HRN-53`, its `06-catalog.md`) **before** writing any
   infrastructure: most of what looks like missing plumbing already has a library
   (`ARC-LAY-8`), and one that brings a new service, such as Redis, waits for a
   person (`turystack-harness` › `HRN-54`).
3. Read the sections your task touches, from the routing table below — the whole
   section, not a remembered summary of it.
4. Consult the installed `@turystack/*` library documentation for setup, API,
   decorators and adapter options. Never reconstruct library usage from this
   skill.

## How a section is written

Every section splits in two, and the split is the point:

- **🌐 Generic pattern** — the portable law. Each rule has a stable id and, when
  the reason is not obvious, a paragraph explaining *why* — a rule you
  understand survives a refactor. It closes with the **Invariants** table, which
  is what a review binds to, and a **Governed by the constitution** table
  mapping each `ARC-…` law to its backend expression.
- **🛠️ Project-specific** — the same rules as TypeScript · NestJS · @turystack ·
  Drizzle · Zod code: mechanisms per rule, ✅ scenarios, and a **❌ Never do**
  block where every item carries the id it violates.

`XXX-n` is **constitutional** (it would survive a stack swap); `XXX-Ln` is a
**stack lint** (it exists because of this toolchain and would invert elsewhere —
still enforced here). A ✅ example is written as the code is: no law id and no
explaining comment inside it, the prose around it says which rule it shows
(`PRJ-13`); a ❌ item names the id it violates as its label.

The **Invariants** table is read column by column: the **id** a review binds
to, the **law** in one line, its **class** (`constitutional` or `stack lint`),
the **gate** that checks it, and the **detector** — how that gate catches the
violation, which is stack-specific and therefore lives in the 🛠️ half.

Every section opens with a **Rules defined here** line naming the ids it owns,
so you can confirm you opened the right file before reading it. A section
that says `none` states no law of its own — everything in it is cited.

## Routing

| Touching | Read |
|---|---|
| Structure, domains, DI, config placement | `01-project-structure.md` |
| Which library answers a need, and whether to ask first | `turystack-harness` › `HRN-53` (`06-catalog.md`) |
| Entity schemas, in the domain; request and response schemas, beside the controller | `02-schemas.md` |
| HTTP controller, request/response contract, availability read for a unique field, counts read for a sliced list | `03-controllers.md` |
| Application operation, composing operations (orchestrator in the domain, flow and step across domains), transaction or saga decision, the operation's `options` (`reader`, `lock`) | `04-use-cases.md` |
| Injecting a table, its registration, which rows each reader sees (`defineReaders`), writing an edited entity back (`update`, `updated_at`), soft delete, a list (`findPage`), a total or a sum (`aggregate`), a join with another domain's table (`with`, `related`), row and advisory locks, indexes, migrations | `05-repositories.md` |
| Entity guards and mutations, change tracking (`EntityOf`, `changes()`) | `06-entities.md` |
| External integration not covered by a lib | `07-adapters.md` |
| Consumer, queue handler, scheduled job or DynamoDB stream; where a handler lives (`consumers/`, `schedulers/`) | `08-background-handlers.md` |
| Domain event semantics, an update's `changes`, a consumer's `where`, whether the work is synchronous or a consumer's | `09-events.md` |
| Error ownership and stable codes | `10-error-handling.md` |
| Authentication, authorization and secure input | `11-security.md` |
| Unit and database cases (one `.test.ts`), e2e tests | `12-testing.md` |
| Logs, metrics and operational signals | `13-telemetry.md` |
| Timeout, retry, circuit breaker, degradation of a dependency | `14-resilience.md` |
| Idempotency key, duplicate delivery, replay × skip | `15-idempotency.md` |
| Full-text search, a search index, facets, reindex — or deciding a list is not a search | `16-search.md` |
| Uploads, downloads, `*_storage_key` (private), `*_url` (public), presigned URLs | `17-storage.md` |

## Before you finish

1. **Scope.** Does every protected operation take its scope from the
   authenticated profile rather than from client input? (`ARC-SEC-1`)
2. **Boundary.** Is the controller/handler still thin — translate, validate
   shape, delegate — with no rule that leaked into it? (`ARC-DEL-1`)
3. **Write strategy.** Transaction, compensation or event: is it stated, and is
   the transaction closed before any external call? (`ARC-CON-1`, `ARC-CON-3`)
4. **Ownership.** Did you write infrastructure that a `@turystack/*` library
   already owns? (`turystack-harness` › `HRN-53`, `ARC-LAY-8`)
5. **Errors.** Is every throw a catalogue class with a stable code, and does
   every catch either produce feedback or rethrow? (`ARC-ERR-3`, `ARC-ERR-7`)
6. **Async.** Does the handler you touched still work if the message arrives
   twice, or late — and is a repeat stopped by the library, never by a key in
   the table? (`ARC-IDM-1`, `ARC-IDM-3`, `IDP-6`)
7. **Tests.** Does the change have the level of test that proves it — and does
   the data come from a factory rather than a literal? (`ARC-TST-1`,
   `ARC-TST-3`)
8. **Exposure.** Any secret newly reachable in a response, log or span?
   (`ARC-SEC-7`)
9. **Uniqueness.** Does every unique constraint a consumer needs to anticipate
   have its own availability read, answering `200` with the same catalogue code
   the write throws? (`CTL-8`, `ARC-CON-4`)
10. **Reuse.** Did you list the domain's `use-cases/` and `orchestrators/`
    before writing one, inject no use-case into a use-case, compose through an
    orchestrator — a flow of `domains/~orchestration` when it takes two
    domains — instead of copying a query or a guard, and name the use-cases
    you reused? Did a step appear only on its second use? Is a variant a parameter of the existing operation rather than
    a sibling? (`ARC-LAY-4`, `ARC-LAY-9`, `ARC-LAY-10`, `UC-10`, `UC-15`, `UC-16`)
11. **Context.** Does each use-case sit in `use-cases/{context}/` and inject
    only its context's repository, with every cross-context write an
    orchestrator and every cross-domain one a flow — and is each read one
    statement with `with`, another domain's data included, with no query in a
    loop? (`PRJ-5`, `UC-8`, `UC-9`, `REP-10`)
12. **Lists.** Is every list a `QuerySchema` at the edge and a `findPage` in the
    use-case, with each param mapped to its column and its value passed as it
    arrived — and does a screen that slices it read `GET /{resources}/counts`
    instead of counting rows or calling the list once per slice? Is no page,
    count or sum made in memory? Does every row
    carry the same `can` the item read does? Is every collection a route answers
    that page — never a bare array nor a `data` without `meta` — with only a
    small join of one item embedded? (`ARC-CTR-8`, `REP-L1`, `CTL-13`,
    `ENT-9`)
13. **Search.** Is it a search at all (`SRC-5`)? If so: does the query take its
    tenant from the scope, go through `SearchService`, and leave every write
    of an external index to a worker? (`SRC-1`, `SRC-2`, `SRC-3`)
14. **Placement.** Is every constant in its entity's `.constants.ts`, nothing
    in `support/` over a repository, no comment citing a law, and a blank line
    between class members and import groups, every e-mail its own
    `*.email.tsx` in JSX beside its topic in the domain's `notifications/`,
    every relations constant `satisfies
    RepositoryWith<…>`, and a seed's rows in `support/<domain>.seed.data.ts`
    with every i18n text in every content locale, every generic helper from
    `@turystack/utils`? In an API, does `app.module.ts` only import modules, with
    each file of `modules/` and `contract/` in its folder? (`PRJ-11`, `PRJ-12`,
    `PRJ-13`, `PRJ-14`, `PRJ-15`, `PRJ-18`, `PRJ-22`, `PRJ-23`, `REP-L3`)
15. **Coverage.** Does every business file you touched have exactly one
    `.test.ts`, its unit and database cases together, at 85% or more from
    that one run — no `.integration.test.ts` — and does each controller have
    its E2E in `apps/api/e2e/`, small — the life of the resource and another
    tenant's refusal —, with every rule proved in the use-case and never again
    over HTTP? (`TST-13`, `TST-19`, `TST-L1`, `TST-18`, `TST-7`, `TST-24`)
16. **Action.** Does every action have its own permission, and does its
    use-case run validate → provider → write → publish → return, writing a
    provider's entity only after the provider confirmed — with the e-mail,
    the audit and the index left to the event's consumers? (`CTL-14`,
    `UC-11`, `UC-12`, `EVT-3`, `EVT-4`)
17. **Edits.** Does every edit go through an entity that `extends
    EntityOf(schema)`, its method only assigning, the use-case stopping at
    `isDirty()` before `repository.update(entity)` and publishing the
    `changes()` it took before the write — with no `updated_at` written by
    hand and a test proving that a request changing nothing writes and
    publishes nothing? (`ENT-10`, `REP-12`, `EVT-13`) And do methods over data
    the entity lacks sit in a child entity of its file, built by the use-case,
    never stored? (`ENT-12`)
18. **Outcomes.** Does an action that answers something other than its record
    answer a standard shape — `next_action`, a code dispatch, a `202` with an
    async operation, `warnings` (the sign-in too, through
    `nextActionResponseSchema`) — never a `redirect_to`, a `{ sent: true }` or
    an empty `202`; does every `429` carry `retry_after`; and does a step the
    person still owes refuse with `access.required_action` from the access
    guard, not from each route? Does each route name only the steps it can
    reach, every outcome shape a named model, with `next_action` and
    `required_actions` absent rather than `null` or `[]`? (`CTL-17`,
    `ERR-L2`, `CTL-18`)
19. **Inline resource.** Does every route answer the resource at the root of
    its body, relations nested by name, never `{ store, location }` — the
    profile the one composite? (`CTL-19`)
20. **Tag.** Is every route's tag an entity of the domain that owns it, in
    PascalCase — an aggregating screen a derived read of its main entity, the
    owner's named exceptions (`Profile`, `Otp`, `PlatformPlan`,
    `PaymentMethod`, `Storage`, `Term`) the only others? (`CTL-2`)
21. **Readers.** Does every table more than one audience reads declare its
    `readers`, every read and write by `where` on it pass
    `reader: options.reader`, a write by key follow a filtered read — and
    does every operation take `execute(input, options?)`, the reader and the
    lock in `options`, with no visibility check on the entity? (`REP-13`,
    `UC-14`, `ENT-11`)
22. **Consumers.** Does each consumer exist for a reason — another domain
    reacts, a slow or retried external effect, a fan-out — and filter with
    `where` instead of an `if`, on a field the event's schema guarantees? And
    does each scheduler's E2E run its Lambda on the emulator and read the
    chain to its end, twice? (`ARC-CON-13`, `EVT-15`, `TST-8`)
23. **Ports.** Does every port stand for a provider outside the system, with
    its adapter in the same domain — another domain's operation reached by a
    flow, never by a port? (`ADP-7`)
24. **Notifications.** Does the topic say who receives it — a team with its
    permission, a group, or people the fact itself fixes — and does the
    use-case read nobody to send it? (`EVT-17`)

Each id above carries a gate binding in its Invariants table, and
`turystack-proof` prints this same list with real pass/fail — `manual` bindings
stop for a person to sign. Binding kinds: `turystack-architecture-pattern` ›
`00-overview.md` › *Gate*.

## Ownership rule

This skill answers **what decision applies and where code belongs**. The library
answers **how its API is registered and called**. If this skill repeats a
library README, the library wins and the duplication should be removed.

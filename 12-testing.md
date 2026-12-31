# Testing

**Concept.** Three levels by the nature of the test, two of them in one file: **unit cases** (pure functions, and use-cases/orchestrators with **everything mocked**) and **database cases** (the use-case with the **real repository**, each case rolled back on a copy of the run's database; only what leaves the process is mocked, through its port) live together in the one `<file>.test.ts` beside what they prove, and run in one `pnpm test`; **E2E** (controllers and queue handlers **with no mocks**, over HTTP: **one suite, two targets** — the app started locally on a disposable database, or a stage — through the test audience). Every business file has exactly one test file of its own, and coverage — at least 85% per file — is measured from that one run of unit and database cases; the E2E proves the wiring and never counts. What checks structure is a gate. A test is named for a behaviour of the product, asserts what someone outside can observe, and fails when the product regresses; test data comes from a factory, not from literals.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack · Drizzle · Zod. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-backend-pattern` › *How
> a section is written*.

## In this file

- [🌐 Generic pattern (portable — stack-independent)](#generic-pattern-portable-stack-independent)
  - [Invariants (the law the gates enforce)](#invariants-the-law-the-gates-enforce)
- [Governed by the constitution](#governed-by-the-constitution)
- [🛠️ Project-specific (TypeScript · NestJS · @turystack · Drizzle · Zod)](#project-specific-typescript-nestjs-turystack-drizzle-zod)
  - [✅ How to do it](#how-to-do-it)
  - [❌ Never do](#never-do)

**Rules defined here:** `TST-1` · `TST-3` · `TST-4` · `TST-5` · `TST-6` · `TST-7` · `TST-8` · `TST-9` · `TST-10` · `TST-11` · `TST-12` · `TST-13` · `TST-14` · `TST-15` · `TST-16` · `TST-17` · `TST-18` · `TST-19` · `TST-20` · `TST-21` · `TST-22` · `TST-23` · `TST-24` · `TST-L1` · `TST-L2` · `TST-L3` · `TST-L4` · `TST-L5` — the law itself is the *Invariants* table below; every ❌ item cites the id it violates.

**Retired ids:** `TST-2` — retired, not renumbered. A review or commit citing
one points at a rule that no longer exists; the number is never reused.

---

## 🌐 Generic pattern (portable — stack-independent)

**TST-1 — three-level pyramid, two levels in one file.**

Each level has a different nature; they are not interchangeable. The first two share the file of what they prove — `<file>.test.ts`, its unit cases with `it`, its database cases with the `test` of `withDatabase` — and one run; there is no `*.integration.test.ts`, no second config, no second script and no coverage merge:

- **Unit cases** — a **simple/pure** function with no injected dependencies and no mocks (a utility, an entity guard/reader, a mapper: input → output), and the **use-cases and orchestrators** with **all** dependencies mocked. Validates the `execute` flow (existence, guards, error propagation) in total isolation from database/network. An orchestrator's spec mocks the use-cases it composes and proves only the order, the hand-off between steps and the failure path — each use-case's own rule is proved once, in its own spec.
- **Database cases** — the **use-case with the real repository**, against a copy of the run's disposable database (Postgres, DynamoDB-local), each case inside a transaction that rolls back, and nothing above it: no API, no controller, no HTTP. They prove what only the store decides — the query, the unique index, the soft delete, the transaction. Every adapter that leaves the process (email, payment, storage, any third party) stays mocked **through its port**; that the adapter speaks to its provider correctly is the E2E's to prove, on a stage.
- **E2E** — **no mocks at all**, exercising the entry points end-to-end (app + real infra): **controllers** (via HTTP request), **schedulers** and **queue handlers** (fire the trigger, read the effect from the outside). One suite, written against HTTP, runs on two targets (`TST-17`): the app the local target starts on a disposable database, and a deployed stage; it reaches state only through the API and the **test audience** (`TST-11`).

**[TST-1]**

**TST-3 — shared setup, never duplicated.**

Common setup and teardown (logger spy, database reset, base state seed) live in a centralized setup file — `vitest.setup.ts` at the package root — and the helpers the specs share live in `src/support/test/` for a domain and in `e2e/support/` for the API's E2E suite (`PRJ-9`). Never replicate a spy or a seed in the body of an individual spec. **[TST-3]**

**TST-4 — multiple inputs → table of named cases.**

Several inputs for the same behavior → a table of named cases; never copy the same test block per value variation. **[TST-4]**

**TST-5 — database cases: the real repository, nothing outside the process.**

A database case runs the use-case on the **real repository** — the repository it boots replaced (any `useValue`, `useFactory`, `useClass` or `useExisting` under `getRepositoryToken`, an `overrideProvider` of it, the database module mocked) makes it a unit case with a slower name, proving the mock's query instead of the database's; the unit cases of the same file keep their `fakeRepository`. Everything that leaves the process is mocked **through its port**: no test file with database cases reaches a provider over the network, so the suite never depends on someone else's uptime — an HTTP client or provider SDK (`axios`, `node-fetch`, `undici`, `https`, `@aws-sdk/*`, `stripe`…) is imported only by the adapter behind the port, never by the test, unless the test `vi.mock`s it. **[TST-5]**

The database is **disposable**: the global setup of the package's one `vitest.config.ts` (`vitest.global.ts`, `testDatabase` of `@turystack/nestjs-testing/database`) creates a database of the run's own on `TEST_DATABASE_URL`'s server, applies the project's migrations, and drops it at the end; each test file with database cases boots on a copy of it (`create database … template …`), so files run side by side, and each case runs in a transaction that rolls back — the file's seed stays, a case's writes never reach the next. A `@Transactional()` method called by a case opens a savepoint there, so its own commit and rollback hold as in production. `withDatabase` is declared at the top of the file or inside a `describe`: it boots at its first case and drops its copy when that suite ends. A case whose code writes through `outsideTransaction`, or races two operations on their own connections, cannot live inside one rolled-back transaction: it declares `{ meta: { committed: true } }`, runs committed, and its database is emptied and seeded again after it — every other case rolls back. Locally the server is `docker compose up --wait`; in CI, the runner's Postgres 16 service — DynamoDB-local joins it only in a project that ran `turystack add dynamodb`, and Redis only in one that ran `turystack add redis --for …` — the generated project has none. A server that does not answer **fails the run loudly** (`ARC-TST-7`) — never a skip.

**TST-6 — e2e: no mocks.**

At the e2e level, **no** dependency is replaced by a mock. The test exercises the full stack (route → controller → use-case → table repository → database). **[TST-6]**

On the local target the database is its own, never the development one: the local target's setup — `vitest.e2e.local.ts` at the package root (`PRJ-9`) — reads `E2E_DATABASE_URL`, refuses to run without it, refuses a URL that names the same database as `DATABASE_URL` (host, port and name compared, not the string) or whose name does not end in `_e2e`, then creates and migrates that database, provisions the workers' own `e2e` stage on the local AWS (`nestjs-events local --stage e2e`, `e2e-<project>-…`, with the functions reading that database — so a worker's effect lands where the suite asserts, never in the development database the `local` stage reads), seeds it and starts the app on it, publishing to that stage's bus, listening on a port of its own. On the local AWS the test inbox reads what the e-mail worker sent through the emulator's SES, each message matched by the test JSON its own header carries — never by count. The setup runs before the application exists, so it is the one place that reads the environment directly — `no-ambient-env` (`ARC-TOP-6`) spares it by its exact path and nothing else. A test never imports a module of the app nor opens its database: it sends requests.

**TST-7 — every controller has its e2e, and it covers auth/ACL + route prefix + round-trip.**

Every controller has its E2E file at the path `TST-18` gives it. A controller e2e validates: authentication (Bearer token), authorization (the route's permission), the surface's correct prefix (`/api/v1/ops/`, `/api/v1/bko/`, etc.) and the minimal round-trip (create → get confirms the state). **[TST-7]**

The contract has no test of its own. Before the run opens, the suite's setup reads the OpenAPI the API under test publishes per audience and refuses to start unless `diffContract(contract, published)` is empty (`ARC-CTR-11`) — on the local target and on every stage; `gate:contract-drift` proves every E2E config passes it the contract.

**TST-8 — schedulers and queue handlers have their own e2e.**

A scheduler or a queue (SQS) handler is tested at the e2e level, in the workers app's `e2e/` at its path mirrored (`src/domains/iam/schedulers/delete-expired-sessions.handler.ts` → `e2e/domains/iam/schedulers/delete-expired-sessions.e2e.test.ts`, `PRJ-16`), on the same two targets as a controller (`TST-17`), through `createHandlerInvoker` of `@turystack/nestjs-events/testing` and one call on both, `handlers.invoke(id, { payload?, scope? })`. It sends the handler the event its real source sends — the bus event, the queue's batch of one, Scheduler's input: on the local target, run by the developer, to the function the handler's entry exports (`Serverless.create`), in-process; on a stage, at the Nightly, to the deployed function `<stage>-<project>-<dom>-<handler>-fn` through `lambda:Invoke` — never on `prd`, where it throws `ProductionInvocationRefusal` before anything is sent. A schedule is invoked with a `scope` of the run's ids, never over the whole base; the invoker refuses it without one. The answer says whether the handler failed (`status`, `error`, `batch_item_failures`) and comes when the handler returns, so an effect after it is read from the outside — the API, or a row of the run through the test audience — with `eventually` (`TST-16`). Every project is born with one, the e-mail consumer (`src/email/send-email.handler.ts` → `e2e/email/send-email.e2e.test.ts`). **[TST-8]**

**A scheduler's E2E proves the whole chain, on the deployed Lambda.** A routine is the start of a chain — it finds the work, publishes one message per item (`ARC-DEL-3`), a consumer handles each, and the effect lands somewhere a person sees. Invoking only the scheduler and checking it did not throw proves none of that. So every scheduler has an E2E that **invokes its Lambda on the emulator's stack** (Floci, the `e2e` stage `nestjs-events local` provisioned — `createHandlerInvoker({ target: 'stage', stage: workersStage() })`, the run refused outside the emulator), and reads the chain to its end:

1. **Data prepared** through the test audience, inside the run's tenant: the rows the routine must act on, and one it must not touch (another state, outside the window, another organization).
2. **The routine runs** — `handlers.invoke('<domain>.<name>', { scope })`, scoped to the run's ids — and succeeds.
3. **The messages it published reach the consumer** on the emulator's bus and queue, the real path, never a direct call of the consumer.
4. **The effect is read back** from the outside, with `eventually`: the state in the database (through the API or `run.readRow`), the event published, the notice in the inbox or in SES (`run.lastMessage`), the refund request created — whatever the routine exists for.
5. **Idempotency** — the routine invoked a second time over the same data produces no second effect: one notice, one row, one event.
6. **The untouched case** — the row it must not act on is read back unchanged.

A consumer with a `where` (`EVT-15`) adds the other side: an event that does not match the filter invokes nothing; one that matches produces the effect. **[TST-8]**

**TST-9 — a controller is tested only end to end.**

A controller has no unit spec: there is no `*.controller.test.ts`. What a unit spec of a controller proves — the route is public, the custom method is `session:sign-out`, a body with fields is refused, the request and response reach the library — is only true when routing, validation, guards and the envelope run together, and that is what its E2E proves — `apps/api/e2e/{audience}/{domain}/{resource}.e2e.test.ts`, one file per controller per audience, the controllers' tree mirrored outside `src` (`CTL-10`). Moving a controller to e2e only moves every one of those assertions into the e2e, `it` by `it`; none is dropped. Coverage then excludes `**/*.controller.ts` in `vitest.config.ts`, so the floor measures what unit and database cases can reach (`TST-19`). The test audience's own controller is no exception: `e2e/test/test-audience.e2e.test.ts`. **[TST-9]**

**TST-10 — a domain that writes through a repository has database cases.**

Every use-case or orchestrator that injects a repository runs at least one database case — the `test` of `withDatabase(…)` from `@turystack/nestjs-testing/database`, called, not skipped — in its own `<operation>.test.ts`, beside its unit cases; a sibling's database cases prove nothing about this one's query, constraint or lock. A repository injected outside an operation (a seed) asks for database cases somewhere in the domain. The domain's one `vitest.config.ts` creates their database: `globalSetup: ['./vitest.global.ts']`, whose file calls `testDatabase(…)`. `pnpm test` runs them with the unit cases. A domain with no repository yet (a catalogue, an entity) has nothing for database cases to prove. **[TST-10]**

**TST-11 — an E2E run owns its data, and removes it.**

The E2E suite reaches the API's **test audience** (`/api/v1/test`, `TestAudienceModule` of `@turystack/nestjs-testing`, behind the stage's `TEST_API_KEY` in `x-api-key`; closed without it) and never writes a row by another way:

- **every row a run writes is `is_test`**: the column is on every table, added by the schema builder (`turystack-modeling-pattern` › `TAB-17`), and the repository stamps it from the test context — never a use-case, a route or the seed. The context is the test's when the request comes through the test audience (`/test/*`), when a product route is called by the E2E with `x-test-run-id` and `x-api-key` (the stage's `TEST_API_KEY`) — the `TestAudienceModule` middleware checks the key and the open run, and without a valid key the header is ignored —, and when a handler runs for an event a run published (the envelope carries the run). A person never marks anything;
- a **run** is opened per suite (`POST /test/runs`), and everything the run creates is answerable to it — the tenants and rows the seed creates are in its **ledger** (`test_run`, `test_run_entry`); what the product creates during the test belongs to a tenant or a person of the run (`organization_id`, `user_id`, `created_by`);
- **the run's scope** — a row is the run's only when it is one of the run's `is_test` tenants, a person at the run's own address, or a row whose tenant column names one of its tenants; the ledger (`POST /test/runs/{run_id}/ledger`) takes nothing else, every foreign key a seeded row holds points at a row of the run or a global row of its tenants' kind (no platform organization, no platform role), and in `prd` the seed writes only rows of the run's tenants — anything else is `403 testing.out_of_run_scope`, and nothing is written;
- **a tenant per file** — `useTenant()` creates the organization and its owner through the product's own use-cases (`TestTenantFactory`), named `e2e-<run_id>-<file>`, the owner at the run's address (`e2e+<stage>-<run_id>-<file>@<TEST_EMAIL_DOMAIN>`); nothing is shared between files;
- the tenant is `is_test` like every other row of the run — so a tenant the product's own sign-up founds inside the run is one too; billing, reports and third parties look at `organization.is_test`, nothing else in the product does;
- a **platform operator of the run** (`POST /test/runs/{run_id}/operators`): a person at the run's address holding the platform role, `is_test`, removed by the cleanup — so the backoffice runs on every target like any other audience. The operator reads every organization, `prd` included, and writes only `is_test` rows or rows at the run's address;
- **`DELETE /test/runs/{run_id}`** proves ownership again, then removes, for good (physically, soft-delete tables included), everything the run is answerable for, descending the foreign keys — never into another tenant's row or a global one — children first, in one transaction; then calls every provider cleaner (`TST-12`); then the ledger — last, and only when every provider succeeded. Every step is idempotent: a second cleanup removes nothing and succeeds. Another run's test row that points at a person of the run by an optional key stays, with the key cleared; when a check ties other columns to that key (`(candidate_user_id is null) = (proposed_at is null)`), the project declares them in `releasedWith` of `TestAudienceModule.register`, and they are cleared in the same update;
- the **Test Sweeper** (`POST /test/sweeps`, a scheduled job of each stage) cleans every run idle for 24 hours or more (`test_run.last_activity_at`, moved by every ledger, seed and tenant call; the cut is never shorter), the `is_test` rows no ledger names any more — in any table — and the people of runs that no longer exist, and each provider's marked objects. A run that fails stops nothing else: it keeps its ledger for the next sweep (`failed_run_ids`), and a sweep that left anything behind answers `500 testing.sweep_incomplete` with its report, so the job fails; the test mark is never changed through `PATCH /test/rows` — an un-marked tenant would escape the sweep. **[TST-11]**

**TST-12 — what a test leaves in a provider is marked, and a cleaner removes it.**

A production adapter with an external effect stamps every object it creates for a test tenant with the run's mark — Stripe `metadata.e2e_run_id`, an S3 key under `e2e/<run_id>/`, a tag; `TestRunMarker.markOf(input.organization_id)` answers the mark, or nothing for a real tenant. The same domain module registers its **`TestResourceCleaner`** (`@RegisterTestResourceCleaner()`): `purge(runId)` removes or cancels in the provider what carries the run's mark, `sweep({ createdBefore })` what any run left before the cut. The cleanup reports per provider; a provider that fails keeps the ledger, so the next cleanup or the sweeper tries again. **[TST-12]**

**TST-13 — the business files are one list, and nothing outside it gets a test of its own.**

A business file is one that decides something. The scope is one list, held by the runner and read by `vitest.config.ts` for `coverage.include`/`exclude`, so the gate and the floor never disagree:

- **in** — `domains/*/src`: entities, use-cases, repositories' queries, orchestrators, helpers; `apps/api/src` outside `controllers/`; `apps/workers/src` outside the handlers; `apps/<spa>/src/features/**`; `packages/web-ui/src`; every `packages/*` with logic;
- **out** — controllers and handlers (proved by the E2E, which does not count), routes (they hold no logic), `*.module.ts`, `main.ts`, config, schemas and contracts (gates), generated files (`~sdk`, `routeTree.gen.ts`), pure types, and the empty `ui/` and `hooks/`.

What is out has no test of its own (what is in has one, `TST-19`) — a module that registers providers, a catalogue of constants, a type, a schema, a config: each is covered by the level that runs it, and a copy per project only tests a library again. What is in is tested even when an E2E goes through it: the test tenant factory every E2E starts with is `src/testing/`, inside the scope, and the E2E never counts toward it. **[TST-13]**

```text
✓ use-cases/role/rename-role/rename-role.test.ts       a use-case decides
✓ entities/otp/otp.entity.test.ts                      the attempts ceiling, the expiry
✓ testing/iam-test-tenant.factory.test.ts              apps/api/src, outside controllers
✓ e2e/console/iam/role.e2e.test.ts                     the controller, outside src
✗ controllers/console/iam/role/role.controller.test.ts the controller has only its E2E
✗ support/iam.providers.test.ts                        the wiring is the wiring
✗ entities/permission/permission.constants.test.ts     a catalogue of constants
```

**TST-18 — the API's E2E lives outside `src`.**

The suite is `apps/api/e2e/`: one `{audience}/{domain}/{resource}.e2e.test.ts` per controller per audience, mirroring `src/controllers/` (the test audience's own as `e2e/test/test-audience.e2e.test.ts`); the helpers the files share in `e2e/support/` (`database`, `harness`, `local-api`, `local-target`, `serve`, `targets`); the scenarios no E2E can reproduce in `e2e/scenarios.exempt.ts`, each with its reason. Nothing under `src/` is an E2E or an E2E helper: `src/` is what the API builds and ships, and a suite that runs against a deployed stage is not part of it. **[TST-18]**

**TST-19 — every business file has exactly one test file, at 85% per file from its unit and database cases.**

Every file in `TST-13`'s scope has exactly one `*.test.ts(x)` beside it — its unit cases and, where it reaches the database, its database cases — and reaches at least 85% of lines, functions, branches and statements in the package's one coverage run (`test:coverage`). The E2E never counts: it exercises the controller and everything under it at once, so counting it would pass a use-case whose rule no test of its own reaches. **[TST-19]**

One file of the scope owes no test: the **declaration-only** file. Its top level holds nothing but imports and re-exports, type-only declarations (`type`, `interface`, `declare module` / `declare global` augmentations), constants that alias another value (`const { customer } = PERMISSION`) and constants built by a single `define*(…)` call whose arguments are data, with at least one type or one such call — `storage.contexts.ts` over `defineStorageContexts` — the shape `config.schema.ts` (`defineConfigSchema`) and `contract.ts` (`defineContract`) already have, which are out of the scope by name (`TST-13`) and whose test `TST-14` refuses. It has no function or branch of its own for a test to reach; the library's `define*` is tested where it is written, and what the data declares is proved by the level that runs it. The gate reads the code, not the name: one function or class declaration, an arrow with a block body, an `enum`, a `let`, a top-level call or statement, a constant computed outside the `define*` call (`Object.keys(x)`, `.extend(…)` chained on it), or a branch in the data (`?:`, `&&`, `||`, `??`) and the file owes its test like any other. A call that builds a value inside the data (`mebibytes(5)`, `z.string().optional()`) and a one-expression arrow are data. The exemption is backend `TST-19`'s only, and a declaration-only file with two test files is still refused.

```text
✓ storage/storage.contexts.ts      no test — imports, a PERMISSION alias, one defineStorageContexts({…}) of data, declare module
✗ storage/storage.contexts.ts      + export function contextOf(…) — a helper of its own: storage.contexts.test.ts is owed
✗ storage/storage.contexts.ts      + maxSizeBytes: process.env.LARGE ? … : … — a branch in the data: the test is owed
```

**TST-14 — a check of structure is a gate, never a test.**

What checks structure or consistency — every mock valid against its schema, the published OpenAPI equal to the contract, every scenario proved at its level, each locale matching the base, an environment that parses — runs in `turystack-proof structure` or in the E2E setup, never as a test file of the project: `gate:contract-mocks`, `gate:scenario-coverage`, `gate:messages-match-base`, the contract check of `e2eConfig({ contract })`. A file named for what it checks — `config.schema.test.ts`, `config.test.ts`, `contract.test.ts`, `scenarios.e2e.test.ts`, `<x>.schema|contract|config|types|constants|module|providers|permissions|exceptions.test.ts`, a `src/i18n/messages.test.ts` — is refused in every app (an API, a web app, a workers app), domain and package alike, at any level, as `.test` or `.spec`, `.ts` or `.tsx`. A locale's completeness is `tsc`'s: every other locale `satisfies LocaleMessages<typeof base>`, so a missing key, an extra key or a value that is not a string fails the typecheck; `gate:messages-match-base` reads what a type cannot — each locale's placeholders, plural forms and ICU against the base, the API's catalogue and every web app's and package's namespaces alike. **[TST-14]**

**TST-15 — a test states a behaviour of the product, and fails when it regresses.**

The name is the behaviour of a use-case or a screen, in the product's words — given and when in the `describe` and the arrange, then in the `it`. The assertion is what someone outside can observe: the HTTP answer, the state read back through the API or the test audience, what the user sees. Never the call the code made. A test that cannot fail for a real regression is not written: a mock asserted called, a library tested again, a large object snapshotted, a getter, a type, a constant, a one-line delegation. **[TST-15]**

```typescript
// ✓ the product's behaviour, its observable outcome
it('a member without role.update cannot rename a role', async () => {
  const refused = await as(member).patch(`roles/${role.role_id}`).send({ name: 'Tesouraria' }).expect(403)

  expect(refused.body.code).toBe('access.forbidden')
})

// ✗ the code's names and its calls
it('should return 403', async () => {})
it('calls roleRepository.update', async () => {
  expect(roleRepository.update).toHaveBeenCalled()
})
```

At the unit level a write port mocked is the outcome of a use-case — `expect(roleRepository.update).toHaveBeenCalledWith(role)` with the event's `changes: { name: { before: 'Financeiro', after: 'Tesouraria' } }` says *what* is written, and `not.toHaveBeenCalled()` that nothing is; a bare `toHaveBeenCalled()` says neither.

**TST-16 — an asynchronous flow is tested end to end, and waited on by its effect.**

When an endpoint creates a record, emits an event, a handler calls a provider and a webhook comes back, the test exercises the whole flow from the outside: the request, then the read of every downstream effect — the handler ran, the provider object exists with the run's mark, the webhook was applied, the message reached the run's mailbox — until it shows, bounded, with backoff (`eventually`). Never a fixed sleep — `setTimeout`, `sleep`, `delay`, a timer of `node:timers/promises` — in a test or in a helper the tests call (`e2e/support/`, a package's test helpers, a setup): a helper that sleeps hides it from every test that calls it. A Unit Test whose code runs a timer drives it with fake timers (`vi.useFakeTimers` + `vi.advanceTimersByTime`) — there the time is an input, nothing is waited for; an E2E never fakes its clock, since a stage's is real. Being asynchronous does not make a flow critical: only the most critical ones — the sign-in, the money, the message a person waits for — are written `smoke(…)` and run in every pull request and after every deploy; the others are written `it(…)` and run at the Nightly, on `dev` with the real provider in its test mode. In `prd` a flow stops at the edge. **[TST-16]**

```typescript
// ✓ the invitation, from the request to the person's mailbox
const sent = await eventually(
  () => run.lastMessage(email, 'invitation'),
  (message) => message !== undefined,
  { timeoutMilliseconds: 15_000, what: 'the invitation in the mailbox' },
)

// ✗ a time instead of the effect
await new Promise((resolve) => setTimeout(resolve, 2000))
```

**TST-17 — one E2E suite, two targets.**

Each controller has one E2E file per audience, outside `src` and mirroring `controllers/` (`apps/api/e2e/{audience}/{domain}/{resource}.e2e.test.ts`), and each queue handler one beside it: written against HTTP through the audience's generated SDK (`createConsole(e2eSdk(session))`, `TST-20`), its people made the way the product makes them at addresses of the run (`run.address(label)`), a tenant from the test audience (`useTenant`). The same files run on both targets:

| Script | Target | Cases | When |
|---|---|---|---|
| `test:e2e:smoke` | the app `vitest.e2e.local.ts` starts on the disposable database | the `smoke(…)` cases | every pull request, every push to the base branch (`E2E Tests`) |
| `test:e2e` | the same local target | every case | every night (`E2E Tests` of the Nightly) |
| `test:smoke` | the stage just deployed (`API_URL`, `TEST_API_KEY`, `STAGE`) | the `smoke(…)` cases | after every deploy, `prd` included (`E2E Smoke`) |
| `test:e2e:full` | the stage `dev` | every case | every night (`E2E Full`) |

Only the most critical cases of the product — the sign-in, the operation that makes money, the read nobody works without — are written `smoke(…)`: they are what a person waits for in every pull request, so most controllers have none. They write in `prd` as anywhere: every request names the run, so what it writes is `is_test` and does not exist outside the run, and the client refuses a write that does not name it. Only a case whose effect no mark holds — a card charged, a handler or a schedule invoked on its own — is `smoke.runIf(outsideProduction())(…)`. Every file runs on every target: the backoffice too, since the test audience hands a run its platform operator (`TST-11`). A single case only the local target can prove — what it prepares or reads back is in the local database, and no route of the test audience reaches it — is written `localOnly(…)` of `@turystack/nestjs-testing/e2e`: it always runs on the local target, never on a stage, and is not a smoke. Never a condition on a variable of the machine (`TST-21`). The refusal of who has no permission is proved by one sweep per audience, `apps/api/e2e/{audience}/access.e2e.test.ts`: every operation of the published document, with no session (401) and with a session that holds no key (403), so a route that forgets its guard fails it the day it is born. A refusal of the business (`iam.last_owner`) belongs to the use-case that decides it (`TST-24`). A `default` no E2E can reproduce — one only a third party produces, such as the social sign-in with no provider key and no mock — is listed in `apps/api/e2e/scenarios.exempt.ts` with its reason (`TST-18`), read by `gate:scenario-coverage` alone and shipped with nothing that goes to production. **[TST-17]**

**TST-24 — a case is proved once, at the cheapest level that can be wrong.**

An E2E costs seconds and a use-case costs milliseconds, and both find a wrong rule. So the E2E keeps only what the lower level cannot see: that the pieces are wired, that the money moves, that a journey across domains arrives.

| What can be wrong | Proved by | How many |
|---|---|---|
| A rule, a transition, a limit, a price, who may be the last owner | the use-case or the entity, asserting the error code | one per rule |
| A filter, a sort, a page, a unique index, two writes at once | the use-case's database cases | one per query |
| The event and the audit row of an action | the use-case that publishes; the handler's E2E that consumes | one each |
| Route, session, serialization, table: the wiring | the controller's E2E: create → read → list → change → act → delete, every operation once | 1 to 3 per file |
| Another tenant's record | the controller's E2E, every operation with an id in one table | 1 per file |
| No session, no permission | the sweep of the audience, over its published document | 1 file per audience |
| A real provider: a payment, a webhook that arrives twice | the E2E of its controller or a journey | the main path and the provider's refusal |
| A path the product cannot break, across domains and workers | a journey | a few per product |

A controller's E2E holds six cases at most, and never a refusal of access (`gate:e2e-wiring-only`): past that, some of them are rules, and belong below. The test of a rule moves down before its E2E leaves, never after. **[TST-24]**

```typescript
// ✓ one life, every operation of the controller, each read back
it('creates, renames, archives and deletes a role @console.createRole:default @console.updateRole:default @console.deleteRole:default', …)
it('answers not found to another organization, on every operation', …)

// ✗ a rule through HTTP, again in the console, the management and the member app
it('refuses a name longer than 80 characters', …)
it('refuses to remove the last owner', …) // remove-member.test.ts asserts iam.last_owner
```

**TST-L5 — a test helper comes from the library that owns the thing it fakes.**

A fake repository, the reader of a drizzle `where`, a fixed clock: each belongs to the library whose type it fakes, published under its `testing` subpath, with vitest as an optional peer dependency. A project that writes its own copies one per domain, and each copy covers the operators someone needed that day — the first `lt` or `like` breaks it. **[TST-L5]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| TST-1 | Three levels with distinct natures; the first two in one file: unit cases (everything mocked) and database cases (the real repository, each case rolled back on the file's copy of the run's database) in the `<file>.test.ts` beside what they prove, one run; E2E (no mocks) apart | constitutional | `gate:test-levels` | Unit/database/E2E scenarios / ❌ |
| TST-3 | Centralized shared setup; never duplicated per spec | constitutional | `gate:shared-setup` | ❌ |
| TST-4 | Multiple inputs → table of named cases; never copy a test block per value | constitutional | `manual` | Database scenario / ❌ |
| TST-5 | Database cases run the real repository on a disposable database (created and migrated by the config's global setup, copied per file, each case rolled back, loud when the server is down); only what leaves the process is mocked, through its port — the booted repository never replaced, no network | constitutional | `gate:database-case-no-io` | Database scenario / ❌ |
| TST-6 | E2E: no mocks; full stack, reached over HTTP only — no module of the app, no database | constitutional | `gate:e2e-no-mocks` | E2E scenario / ❌ |
| TST-7 | Every controller has its e2e at `apps/api/e2e/{audience}/{domain}/{resource}.e2e.test.ts`, small: the life of the resource through every operation, and the refusal of another tenant. What a use-case already proves is not repeated here (`TST-24`) | constitutional | `gate:controller-e2e` · `manual` | E2E scenario / ❌ — the gate reads that the file exists; what it covers is review |
| TST-8 | Schedulers and queue handlers have their own e2e, at their path mirrored under the app's `e2e/` (trigger → effect read from the outside), on both targets; a scheduler's invokes its Lambda on the emulator's stack and reads the chain to its end — data prepared → the routine publishes its work messages → the consumer handles them → the effect read back — with a second run that duplicates nothing and a row it must not touch read back unchanged; a consumer with a `where` proves an event outside the filter invokes nothing | constitutional | `gate:handler-e2e` · `manual` | E2E scenario |
| TST-10 | Every use-case or orchestrator that injects a repository runs database cases (`withDatabase` of `@turystack/nestjs-testing/database`) in its own `.test.ts`, and the domain's one `vitest.config.ts` runs a global setup that calls `testDatabase(…)` | constitutional | `gate:domain-database-tests` | Database scenario / ❌ |
| TST-11 | An E2E run owns its data: test audience behind `TEST_API_KEY`, a run and its ledger, a tenant and a platform operator per run on request, every row it writes `is_test` — stamped by the repository from the test context (the test audience, a product route called with `x-test-run-id` + a valid `x-api-key`, a handler of a run's event), never by the code —, nothing outside the run's tenants and address written or tracked (403), `DELETE /test/runs/{run_id}` purges down the relations then the providers then the ledger, idempotently; the Test Sweeper cleans runs idle 24 h or more and `is_test` rows no ledger names | constitutional | `manual` | E2E scenario / ❌ |
| TST-12 | An adapter with an external effect stamps the run's mark on what it creates for a test tenant and registers a `TestResourceCleaner` (`purge`, `sweep`) in its domain module; a sender keeps what it sent readable as a `TestMessageSource` | constitutional | `manual` | ❌ |
| TST-13 | The business files are one list, held by the runner and read by `coverage.include` (in: `domains/*/src`, `apps/api/src` outside controllers, `apps/workers/src` outside handlers, `apps/<spa>/src/features/**`, `packages/web-ui/src`, `packages/*` with logic; out: controllers, handlers, routes, `*.module.ts`, `main.ts`, config, schemas, contracts, generated files, pure types); nothing out of it gets a test of its own | constitutional | `manual` | ❌ |
| TST-14 | A check of structure — mocks against their schema, the OpenAPI against the contract, scenarios against the tests that prove them, a catalogue against its base (keys by `tsc`, placeholders by the gate, web and backend) — is a gate, never a project test | constitutional | `gate:no-structure-test` · `gate:messages-match-base` | ❌ |
| TST-15 | A test is named for a behaviour of the product, in English (`turystack-architecture-pattern` › `ARC-TST-10`), and asserts what someone outside observes; never `should …` / `calls …`, never a bare mock-was-called, a library again, a snapshot, a getter, a type or a constant | constitutional | `gate:test-name-behaviour` · `manual` | ✓/❌ |
| TST-16 | An asynchronous flow is tested end to end and waited on by its effect (`eventually`, bounded, with backoff), written `smoke(…)` only when it is one of the most critical; never a fixed sleep, in any test or test helper; fake timers only in a Unit Test that drives a timer, never in E2E | constitutional | `gate:e2e-no-sleep` | ✓/❌ |
| TST-17 | One E2E suite, two targets: one file per controller per audience in `apps/api/e2e/` (and per handler, beside it), over HTTP through the generated SDK (`TST-20`), every file on every target — no local-only file, and a case only the local database can prove is `localOnly(…)`; only the most critical cases are `smoke(…)`; `test:e2e:smoke` runs those on the local target in every pull request, `test:e2e` every case there at the Nightly, `test:smoke` the `smoke(…)` cases on a stage after each deploy, `test:e2e:full` every case at the Nightly | constitutional | `manual` | E2E scenario |
| TST-18 | The API's E2E lives outside `src`: `apps/api/e2e/{audience}/{domain}/{resource}.e2e.test.ts`, one per controller per audience, helpers in `e2e/support/`, the `default` scenarios no E2E can reproduce with their reason in `e2e/scenarios.exempt.ts`; no `*.e2e.test.ts` or E2E helper under `src/` | constitutional | `gate:e2e-outside-src` | E2E scenario / ❌ |
| TST-19 | Every file in `TST-13`'s scope has exactly one `*.test.ts(x)` beside it, holding its unit and database cases, and ≥ 85% lines, functions, branches and statements in that one coverage run — the E2E never counts; a declaration-only file (imports, types, `declare module`, constants from a single data-only `define*(…)` call) owes none | constitutional | `gate:business-file-tested` · `manual` | Mechanisms / ❌ — the gate reads that exactly one test file exists, and reads the code for the declaration-only exemption; the floor is the coverage run's |
| TST-20 | Where the suite has its generated SDKs (`apps/api/e2e/~sdk/{audience}`), an E2E calls the API through them — `createMember(e2eSdk(session))` — never with a path in text: no `apiClient()` request, no helper that takes a path; except the test audience, a webhook and a body sent as its bytes (`sendRaw`). A suite on its way there declares the calls left in the root `package.json` › `turystack.e2eDirectCallCeiling`, which only goes down | constitutional | `gate:e2e-no-direct-call` | E2E scenario / ❌ |
| TST-21 | A test never skips itself: no `if (!env) return`, no `skipIf`/`runIf` on a missing variable or service, no `.skip`/`.todo` — without what it needs it fails, saying what is missing; the one exception is `smoke.runIf(outsideProduction())` | constitutional | `gate:no-silent-skip` · `manual` | ❌ |
| TST-22 | A test that makes a dependency fail shows the failure happened: it asserts that call, or the refusal the failure becomes — otherwise it stays green when the call is renamed and the fake is never reached | constitutional | `gate:failure-spy-used` · `manual` | ❌ |
| TST-23 | A test uses what its subject publishes: never a member that starts with `_`, never a cast that opens a private one | constitutional | `gate:no-private-in-test` · `manual` | ❌ |
| TST-24 | A case is proved once, at the cheapest level that can be wrong: a rule, a limit, a filter, an event, in the use-case or the entity; the wiring, the money and the journeys, in the E2E; the access, in one sweep per audience. A second audience of the same operation proves its own wiring, never the rule again | constitutional | `gate:e2e-wiring-only` | TST-24 / ❌ |
| TST-9 | A controller is tested only end to end: no `*.controller.test.ts`; its `apps/api/e2e/{audience}/{domain}/{resource}.e2e.test.ts` — one per controller per audience — proves its wiring, and the rules stay with the use-case (`TST-24`); coverage excludes `**/*.controller.ts` | constitutional | `gate:controller-folder` | E2E scenario / ❌ |
| TST-L1 | Suffixes: `*.test.ts` placed next to the file it tests — a rule across several contracts, which has no file of its own, goes to `contract/tests/` (`PRJ-23`) — (use-case: `use-cases/<context>/<operation>/<operation>.test.ts`), its unit and database cases together, run by the package's one `vitest.config.ts` — except a controller, which has only its e2e (`TST-9`); the API's `*.e2e.test.ts` under `apps/api/e2e/`, never under `src/`, run by `vitest.e2e.config.ts`; no `*.integration.test.ts` and no `vitest.integration.*`; each config's setup and global setup sit at the package root (`PRJ-9`) | stack lint | `gate:test-file-placement` · `gate:no-integration-test-file` | Unit/database/E2E scenarios |
| TST-L2 | Mocks via Vitest (`vi.fn()`, `Mocked<T>`, `mockResolvedValueOnce`, `mockRejectedValueOnce`) | stack lint | `manual` | Database scenario |
| TST-L3 | Unit cases: each injected table a `fakeRepository<'t'>()` handed to the constructor; database cases: `withDatabase({ providers, tables, … })` with the real tables; each port mocked by its `Symbol` in both; composed use-cases per class | stack lint | `manual` | Database scenario |
| TST-L4 | A controller's e2e calls the audience's generated SDK with `e2eSdk(session)` and reads the answer with `expectSuccess`/`expectFailure`; `apiClient()` is left for what no SDK has — the test audience, a webhook, a body sent as its bytes; never `supertest` or an `AppModule` | stack lint | `manual` | E2E scenario |
| TST-L5 | Test helpers come from the owning library's testing subpath — `@turystack/nestjs-database/testing` (`fakeRepository<'t'>()`, `readQuery`, `passThroughTransactions`, `schemaStatements`), `@turystack/nestjs-context/testing` (`fixedClock(now)`), `@turystack/nestjs-testing/database` (`withDatabase`, `testDatabase`), `@turystack/nestjs-testing/e2e` (`apiClient`, `testRun`, `useTenant`, `smoke`, `eventually`, `TestAudienceClient`); no `*.test-utils.ts`, no local `function fake<…>`, no `{…} as ClockService` | stack lint | `gate:no-local-test-helper` | Database scenario / ❌ |

`TST-2` was retired: "test data comes from a factory derived from the contract"
is `ARC-TST-3`, and stating it twice meant two ids for one law. Anything citing
`TST-2` now cites `ARC-TST-3`. Ids are otherwise stable across versions.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-TST-1` | Each level asks a distinct question. | unit cases ask about the rule and the flow, database cases about the store, E2E about the wiring |
| `ARC-TST-2` | The lowest level runs without infrastructure. | a unit case opens no connection and fakes every table; the database cases of the same file boot through `withDatabase`, never by hand |
| `ARC-TST-3` | Data comes from a factory derived from the contract. | `makeXxx` derived from the Zod schema; never a hand-built entity |
| `ARC-TST-4` | Infra semantics are proven against real infra. | the database cases run the real database; the E2E the whole system |
| `ARC-TST-5` | A handler has a duplicate-delivery case **and** an out-of-order case. | the consumer e2e of `TST-8` covers both, not just the happy path |
| `ARC-TST-6` | The fast level never pays for the slow one's configuration. | the E2E's three configs — `vitest.e2e.config.ts` and the two stage ones — apart from the package's `vitest.config.ts`; database cases share that one config (one file per business file, one run, one coverage report), each file on its own database copy and each case rolled back, so the run stays parallel |
| `ARC-TST-7` | A test fails loud when the infrastructure is missing. | the test database's global setup (`testDatabase`) and the e2e ones throw on a server that does not answer; they never skip silently |
| `ARC-TST-8` | Coverage is per file, from the levels below end to end. | every business file of `TST-13`'s list has exactly one test file, ≥ 85% per file from its unit and database cases in one run, the E2E never counted (`TST-19`) |


---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack · Drizzle · Zod)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **The examples carry no law id** (`PRJ-13`); a test may keep a one-line comment that says why, and a ❌ block names the id it violates as its label.

**Mechanisms per rule (NestJS · Vitest):**

- **TST-1** — `<file>.test.ts` **placed next to the file it tests** (a use-case's lives in the operation's folder: `use-cases/<context>/<operation>/<operation>.test.ts`), its unit cases with vitest's `it` and its database cases with the `test` `withDatabase(…)` returns, in one `describe` each, run by the package's one `vitest.config.ts` (`pnpm test`); the API's E2E in `apps/api/e2e/<audience>/<domain>/<resource>.e2e.test.ts`, run by `vitest.e2e.config.ts` locally and the two stage configs.
- **ARC-TST-3** — factory `makeOrder` derived from the schema in `entities/order/order.mock.ts` (each aggregate's `<entity>.mock.ts`, in its folder under `entities/`, exported by its barrel); override fields via spread. Every key in a mock or a fixture is `generateId('<prefix>')` of `@turystack/fields/id` with the table's prefix (`order_id: generateId('ord')`), never `'missing'`, `'organization'` or a UUID: the entity's schema refuses a malformed id and another table's (`turystack-modeling-pattern` › `TAB-20`).
- **TST-3** — global setup in `vitest.setup.ts` at the package root, referenced in `vitest.config.ts`; the local target's in `vitest.e2e.local.ts` (`localSetup` of `e2eConfig`); the E2E helpers the specs share in `apps/api/e2e/support/` (`database`, `e2e-stage`, `harness` — sign-up, sign-in, the operator, the mailbox —, `local-api`, `local-target`, `serve`, `targets`); a domain's in `src/support/test/`.
- **TST-4** — `it.each([...])('description $field', ({ ... }) => { ... })`.
- **TST-5** — `const databaseTest = withDatabase({ imports: [ContextModule.register()], providers, relationsResolver: databaseRelations, schemaResolver: databaseSchema, seed: (database) => database.get(SeedIam).execute(), tables })` from `@turystack/nestjs-testing/database`: the use-case, the real repositories on the file's copy of the run's database, the real clock; every port that leaves the process as a `useValue` mock; a case is `databaseTest('…', async ({ database }) => { … })`, reaching `database.get(GetRoleUseCase)` and `database.repository('role')`. Global setup `vitest.global.ts`: `export const { setup, teardown } = testDatabase({ environmentFile, migrationsFolder })`; setup file `vitest.setup.ts`: `passThroughTransactions()` of `@turystack/nestjs-database/testing`, so a unit case runs a `@Transactional()` method as written.
- **TST-10** — `domains/<name>/vitest.config.ts` = `backend({ alias, globalSetup: ['./vitest.global.ts'], include: ['src/**/*.test.ts'], setupFiles: ['./vitest.setup.ts'] })`; `TEST_DATABASE_URL` names the server (`.env` locally, the job's Postgres service in CI).
- **TST-11** — the API registers `TestAudienceModule.register((config) => ({ apiKey: config.get('TEST_API_KEY'), emailDomain: config.get('TEST_EMAIL_DOMAIN'), stage: config.get('STAGE'), tables, tenantFactory }))`; the schema declares the ledger (`test_run`, `test_run_entry` — `testAudienceTables` of `@turystack/nestjs-testing/postgresql` is its shape, checked at boot), and no table declares `is_test`: the schema builder adds it to each (`is_test boolean not null default false`), and declaring it by hand fails at boot. The middleware of `TestAudienceModule` marks the context of a product request that carries `x-test-run-id` and a valid `x-api-key` (`runInTest` of `@turystack/nestjs-context`, whose `ContextModule` the API and the workers import) and refuses one that names a run it does not prove (`403 testing.run_not_proven`); the web E2E sends the same pair to the API's origin only (`extraHTTPHeaders`), and the stage's CORS accepts them. The tenant factory is `src/testing/<domain>-test-tenant.factory.ts`, composing the domain's own orchestrators; the operator is `run.operator()` (`POST /test/runs/{run_id}/operators`). The suite: `const run = await new TestAudienceClient({ apiUrl, apiKey }).openRun()`, `const tenant = useTenant(() => run)`, `await run.cleanup()`; the sweeper: `client.sweep()`.
- **TST-12** — the adapter reads `TestRunMarker.markOf(input.organization_id)` (`@Optional()` where the audience is not registered) and writes the mark; its cleaner is `@RegisterTestResourceCleaner()` + `implements TestResourceCleaner`, a provider of the domain's module.
- **TST-6** — `createConsole(e2eSdk(session))` per person; every request goes through it, the target's database behind the API alone.
- **TST-7** — `expectFailure(await stranger.order.get({ path: { order_id: order.order_id } }), 404, 'order.not_found')`, for every operation with an id, in one case; a refused body is `invalid(body, { 'seller.email': 'x', omit: ['name'] })`, typed as the body.
- **TST-13 · TST-14** — no `config.schema.test.ts`, `contract.test.ts`, `contract.e2e.test.ts`, `scenarios.e2e.test.ts`, `<x>.schema.test.ts`, `<domain>.providers|permissions|exceptions.test.ts` or `src/i18n/messages.test.ts` (backend or web); `turystack-proof structure` runs the contract (`gate:contract-mocks`, `gate:scenario-coverage`) and the catalogue (`gate:messages-match-base`); a `default` only a third party produces goes in `apps/api/e2e/scenarios.exempt.ts`, with the reason — never in `src/contract/contract.ts`, which ships to production.
- **TST-15** — `describe('a member of the console')` + `it('cannot rename a role without role.update')`; the assertion on `refused.status` / `refused.body.code` / the read back.
- **TST-16** — `eventually(read, until, { timeoutMilliseconds, what })` of `@turystack/nestjs-testing/e2e`; the run's mailbox `run.lastMessage(to, kind)` (`GET /test/runs/{run_id}/messages`); a row of the run `run.findRows(table, where)` / `run.readRow(table, id)`.
- **TST-17** — `e2eConfig({ contract: './src/contract/contract.ts', include: ['e2e/**/*.e2e.test.ts'], localSetup: './vitest.e2e.local.ts', root, suite: 'full', target: 'local' })` and the stage pair (`target: 'stage'`, `suite: 'smoke' | 'full'`), no file excluded from either; `smoke(name, test)` and `smoke.runIf(outsideProduction())(…)`, tagged `smoke` for `tagsFilter`.
- **TST-9** — `apps/api/e2e/{audience}/{domain}/{resource}.e2e.test.ts`, one per controller per audience, mirroring `src/controllers/{audience}/{domain}/{resource}/`; `coverage: { exclude: ['**/*.controller.ts', …] }` in `vitest.config.ts`.
- **TST-13 · TST-19** — the runner holds the scope list, and `vitest.config.ts` reads it for `coverage.include`/`exclude`; `gate:business-file-tested` refuses a file of the scope with no test file of its own, or with two — exempting, by reading its code, a backend file that is declaration-only; `test:coverage` (`vitest run --coverage`) holds the per-file floor on the one run, locally and in `Unit Tests · <project>`.
- **TST-8** — `const handlers = createHandlerInvoker({ handlers: { 'invoice.mark-overdue': { domain: 'bil', handler: 'MarkOverdueInvoicesHandler', source: 'schedule' } }, target: 'local', functions: { MarkOverdueInvoicesHandler: handler } })`, on a stage `{ handlers, project, stage, target: 'stage' }`; `await handlers.invoke(id, { payload?, scope? })` → `{ status, result?, error?, batch_item_failures, duration_milliseconds, function_name }`; a `schedule` takes `scope: { organization_ids?, user_ids? }`; the effect through `eventually` (`TST-16`).
- **TST-L1** — suffixes `.test.ts` / `.e2e.test.ts` configured in `vitest.config.ts` (`backend()`, which leaves the E2E out) / `vitest.e2e.config.ts` (`backendE2e()`, over `e2e/`); coverage with thresholds of **85** per file (lines/functions/branches/statements), the floor `@turystack/config` holds, one report in `coverage/`. No E2E report is ever merged, and there is nothing else to merge.
- **TST-L2** — Vitest: `vi.fn()`, `Mocked<T>`, `mockResolvedValueOnce`, `mockRejectedValueOnce`.
- **TST-L3** — a unit case hands the constructor `fakeRepository<'order'>({ findFirst: … })`, listing only the methods the use-case calls; a database case passes the real tables to `withDatabase({ tables })` and mocks only the ports: a port by its `Symbol` `{ provide: PAYMENT_GATEWAY_PORT, useValue: paymentGatewayPort }`; a composed use-case per class `{ provide: ProcessPaymentUseCase, useValue: processPaymentUseCase }` in an orchestrator's unit cases.
- **TST-L4** — `import { e2eSdk, expectFailure, expectSuccess, invalid } from '@turystack/nestjs-testing/e2e'` and `import { createConsole } from '../../~sdk/console/index.js'`; another client that takes a `fetch` receives `testFetch`, which carries the run's headers and refuses a write in `prd` that does not name the run.
- **TST-L5** — `import { fakeRepository, readQuery } from '@turystack/nestjs-database/testing'`, `import { withDatabase } from '@turystack/nestjs-testing/database'` and `import { fixedClock } from '@turystack/nestjs-context/testing'`; `fakeRepository<'order'>()` answers `where` with drizzle's real operators, so a spec never lists them by hand.

### ✅ How to do it

**Unit — pure function (utility, entity guard): no DI, no mocks:** `[TST-1, ARC-TST-3, TST-4, TST-L1]`

```typescript
import { describe, expect, it } from 'vitest'

import { slugify } from '@/support/slugify'

import { orderExceptions } from '@/support/order.exceptions'

import { makeOrder } from './order.mock'

describe('slugify', () => {
  it.each([
    { expected: 'acme-corp', input: 'Acme Corp' },
    { expected: 'acao-rapida', input: 'Ação Rápida' },
  ])('slugifies $input', ({ input, expected }) => {
    expect(slugify(input)).toBe(expected)
  })
})

describe('OrderEntity.checkIfCanPay', () => {
  it('throws when already paid', () => {
    expect(() => makeOrder({ status: 'paid' }).checkIfCanPay()).toThrow(
      orderExceptions.alreadyPaid,
    )
  })
})
```

**Unit — use-case with everything mocked (each table a `fakeRepository` handed to the constructor); one spec per use-case, placed in the operation's folder (`use-cases/order/create-order/create-order.test.ts`):** `[TST-1, ARC-TST-3, TST-4, TST-L1, TST-L2, TST-L3, TST-L5]`

```typescript
import { describe, expect, it } from 'vitest'

import { generateId } from '@turystack/fields/id'
import { fakeRepository } from '@turystack/nestjs-database/testing'

import { orderExceptions } from '@/support/order.exceptions'

import { makeOrder } from '@/entities/order'
import { CreateOrderUseCase } from './create-order'

describe('CreateOrderUseCase', () => {
  it('saves and returns the order', async () => {
    const row = makeOrder()
    const orderRepository = fakeRepository<'order'>({ insert: row })

    await expect(
      new CreateOrderUseCase(orderRepository).execute({
        customer_id: row.customer_id,
        organization_id: row.organization_id,
        total_in_cents: 9990,
      }),
    ).resolves.toBe(row)
  })

  // multiple inputs → it.each is mandatory
  it.each([
    { reason: 'zero', total_in_cents: 0 },
    { reason: 'negative', total_in_cents: -1 },
  ])('rejects invalid total ($reason)', async (invalid) => {
    // no method declared: a write here would fail the case
    const orderRepository = fakeRepository<'order'>({})

    await expect(
      new CreateOrderUseCase(orderRepository).execute({
        customer_id: generateId('cus'),
        organization_id: generateId('org'),
        total_in_cents: invalid.total_in_cents,
      }),
    ).rejects.toThrow(orderExceptions.invalidTotal)
  })
})
```

> The factory stays in `entities/order/order.mock.ts`, beside its entity — shared by every spec through the aggregate's barrel. Each operation has its own spec, cast from the same mold:

```typescript
// use-cases/invoice/get-invoice/get-invoice.test.ts — a table with readers
const reader = { kind: 'team', organization_id: generateId('org') } as const

it('reads the invoice as the caller', async () => {
  const row = makeInvoice()
  const billingInvoiceRepository = fakeRepository<'billing_invoice'>({ findByIdOrThrow: row })

  await expect(
    new GetInvoiceUseCase(billingInvoiceRepository).execute({ invoice_id: row.invoice_id }, { reader }),
  ).resolves.toBe(row)

  // whose invoice it is, the table's readers answer: the case proves the reader arrived
  expect(billingInvoiceRepository.findByIdOrThrow).toHaveBeenCalledWith(
    row.invoice_id,
    expect.anything(),
    { reader },
  )
})

it('throws the domain notFound when missing', async () => {
  // the fake throws what the use-case passed — proving the code is the domain's, not the library's
  const billingInvoiceRepository = fakeRepository<'billing_invoice'>({
    findByIdOrThrow: async (_id: string, notFound: () => Error) => {
      throw notFound()
    },
  })

  await expect(
    new GetInvoiceUseCase(billingInvoiceRepository).execute({ invoice_id: generateId('inv') }, { reader }),
  ).rejects.toThrow(invoiceExceptions.notFound)
})

// use-cases/order/delete-order/delete-order.test.ts — a table one audience reads
it("refuses another organization's order", async () => {
  const row = makeOrder()
  // softDeleteById is not declared: reaching it would fail the case
  const orderRepository = fakeRepository<'order'>({ findByIdOrThrow: row })

  await expect(
    new DeleteOrderUseCase(orderRepository).execute({
      order_id: row.order_id,
      organization_id: generateId('org'),
    }),
  ).rejects.toThrow(orderExceptions.notFound)
})

it('soft-deletes, never deletes', async () => {
  const row = makeOrder()
  const orderRepository = fakeRepository<'order'>({ findByIdOrThrow: row, softDeleteById: row })

  await new DeleteOrderUseCase(orderRepository).execute({
    order_id: row.order_id,
    organization_id: row.organization_id,
  })

  expect(orderRepository.softDeleteById).toHaveBeenCalledWith(row.order_id)
})
```

An update's spec proves both sides of the `isDirty()` guard (`EVT-13`): the
change written and announced with its `before` and `after`, and the request
that changes nothing writing and publishing nothing. The mock the read returns
stands for a loaded row, so it is marked with `trackEntity` (`06-entities.md`
› `ENT-L4`); an untracked mock makes `isDirty()` throw:

```typescript
// use-cases/role/update-role/update-role.test.ts
it('renames the role and announces the change', async () => {
  const role = trackEntity(mockRole({ name: 'Financeiro' }))
  roleRepository.findByIdOrThrow.mockResolvedValueOnce(role)
  roleRepository.update.mockImplementationOnce(async (entity) => entity)

  await updateRoleUseCase.execute({ ...input, name: 'Tesouraria' })

  expect(roleRepository.update).toHaveBeenCalledWith(role)
  expect(publisherService.publish).toHaveBeenCalledWith(
    RoleUpdated,
    expect.objectContaining({
      changes: { name: { after: 'Tesouraria', before: 'Financeiro' } },
    }),
  )
})

it('writes and publishes nothing when the name is the one it has', async () => {
  const role = trackEntity(mockRole({ name: 'Financeiro' }))
  roleRepository.findByIdOrThrow.mockResolvedValueOnce(role)

  await expect(
    updateRoleUseCase.execute({ ...input, name: 'Financeiro' }),
  ).resolves.toBe(role)

  expect(roleRepository.update).not.toHaveBeenCalled()
  expect(publisherService.publish).not.toHaveBeenCalled()
})
```

On the database the same guard reads from outside: the second identical
request leaves `updated_at` where the first put it.

**Unit — orchestrator with its use-cases mocked; proves order, hand-off and the failure path, never a use-case's rule again (`orchestrators/user/onboard-user/onboard-user.test.ts`):** `[TST-1, TST-L1, TST-L2]`

```typescript
const createUserUseCase = { execute: vi.fn() } as unknown as Mocked<CreateUserUseCase>
const createWalletUseCase = { execute: vi.fn() } as unknown as Mocked<CreateWalletUseCase>
// in the TestingModule: OnboardUserOrchestrator + both use-cases as useValue

it('creates the wallet for the user it just created', async () => {
  const user = makeUser()
  createUserUseCase.execute.mockResolvedValueOnce(user)

  await expect(onboardUserOrchestrator.execute(input)).resolves.toBe(user)
  expect(createWalletUseCase.execute).toHaveBeenCalledWith({ user_id: user.user_id })
})

it('stops when the user is refused', async () => {
  createUserUseCase.execute.mockRejectedValueOnce(userExceptions.emailTaken)

  await expect(onboardUserOrchestrator.execute(input)).rejects.toThrow(userExceptions.emailTaken)
  expect(createWalletUseCase.execute).not.toHaveBeenCalled()
})
```

**Database cases — the use-case on the real repository, in the same file as its unit cases (`use-cases/order/create-order/create-order.test.ts`); what the database decides, never the flow again:** `[TST-1, TST-5, TST-10, TST-L1, TST-L3, TST-L5]`

```typescript
import { describe, expect, it } from 'vitest'

import { ContextModule } from '@turystack/nestjs-context'
import { fakeRepository } from '@turystack/nestjs-database/testing'
import { withDatabase } from '@turystack/nestjs-testing/database'

import { databaseRelations, databaseSchema } from '@acme/database'

import { orderExceptions } from '@/support/order.exceptions'

import { salesTables } from '@/database.tables'
import { CreateOrderUseCase } from '@/use-cases/order/create-order'

const databaseTest = withDatabase({
  imports: [ContextModule.register()],
  providers: [
    CreateOrderUseCase,
    // what leaves the process is mocked through its port, at this level too
    { provide: PAYMENT_PORT, useValue: paymentPort },
  ],
  relationsResolver: databaseRelations,
  schemaResolver: databaseSchema,
  tables: salesTables,
})

describe('CreateOrderUseCase', () => {
  it('refuses an order with no item before reading anything', async () => {
    const orderRepository = fakeRepository<'order'>({})

    await expect(
      new CreateOrderUseCase(orderRepository).execute({ ...input, items: [] }),
    ).rejects.toThrow(orderExceptions.empty)
  })
})

// each case runs in a transaction that rolls back: it seeds what it needs
describe('CreateOrderUseCase, on the database', () => {
  databaseTest('refuses a second order with the same number — the unique index answers', async ({ database }) => {
    await database.get(CreateOrderUseCase).execute(input)

    await expect(database.get(CreateOrderUseCase).execute(input)).rejects.toThrow(
      orderExceptions.numberTaken,
    )
  })

  databaseTest('reads back what it wrote, as the column keeps it', async ({ database }) => {
    const order = await database.get(CreateOrderUseCase).execute(input)

    await expect(database.repository('order').findById(order.order_id)).resolves.toMatchObject({
      total_in_cents: 9990,
    })
  })
})
```

```typescript
// vitest.global.ts — the run's database, created and migrated once, dropped at the end
export const { setup, teardown } = testDatabase({
  environmentFile: path.resolve(root, '../../.env'),
  migrationsFolder: path.resolve(root, '../../packages/database/drizzle'),
})

// vitest.setup.ts — a unit case runs a @Transactional() method as written
import { passThroughTransactions } from '@turystack/nestjs-database/testing'

passThroughTransactions()
```

**E2E through the test audience — the run of the execution, a tenant per file, people at the run's address, a cleanup that leaves nothing:** `[TST-6, TST-11, TST-12, TST-17]`

```typescript
// the global setup opened the run; its teardown removes everything it holds
const run = testRun()
const tenant = useTenant(() => run) // e2e-<run_id>-<file>, its owner at the run's address

it('signs up a person at an address of the run', async () => {
  const email = run.address('ana') // e2e+<stage>-<run_id>-ana@<TEST_EMAIL_DOMAIN>
  // the person and the organization they found are is_test: the request runs in the test context
})
```

**The port mocked by its `Symbol` (never the adapter, never the real SDK), in the unit and the database cases:** `[TST-1, TST-5, TST-L1, TST-L2, TST-L3]`

```typescript
// the port mocked by its Symbol; nothing under adapters/ is imported, no real SDK/HTTP
const paymentGatewayPort = { refund: vi.fn() } as Mocked<PaymentGatewayPort>
paymentGatewayPort.refund.mockResolvedValueOnce({ status: 'succeeded' })
// in the TestingModule: { provide: PAYMENT_GATEWAY_PORT, useValue: paymentGatewayPort }
```

**E2E — controller: over HTTP with the target's client; the life of the resource, and another tenant's refusal; the controller's only test, outside `src` and mirroring its folder (`apps/api/e2e/console/sales/order.e2e.test.ts`), the same file on the local target and on a stage:** `[TST-1, TST-6, TST-7, TST-9, TST-15, TST-17, TST-18, TST-24, TST-L1, TST-L4]`

```typescript
import { beforeAll, describe, expect, it } from 'vitest'

import { e2eSdk, expectFailure, expectSuccess, smoke, testRun, useTenant } from '@turystack/nestjs-testing/e2e'

import { ownerOf, type Session, signUp } from '../../support/harness.js'
import { createConsole } from '../../~sdk/console/index.js'

describe('an owner of the console, with an order', () => {
  let owner: Session
  let stranger: Session

  beforeAll(async () => {
    owner = await signUp()
    stranger = await signUp()
  })

  it('places, finds, changes and cancels it @console.createOrder:default @console.listOrders:default @console.getOrder:default @console.updateOrder:default @console.cancelOrder:default', async () => {
    const console = createConsole(e2eSdk(owner))
    const orderCreated = expectSuccess(await console.order.create({ body: { total_in_cents: 9990 } }), 201)
    const path = { order_id: orderCreated.order_id }

    expectSuccess(await console.order.update({ body: { note: 'Leave at the door' }, path }), 200)
    expect(expectSuccess(await console.order.get({ path }), 200).note).toBe('Leave at the door')

    expectSuccess(await console.order.cancel({ path }), 200)

    const canceledOrders = expectSuccess(await console.order.list({ query: { status: 'canceled' } }), 200)

    expect(canceledOrders.data.map((order) => order.order_id)).toEqual([orderCreated.order_id])
  })

  it('is not found by another organization, on any operation', async () => {
    const orderCreated = expectSuccess(
      await createConsole(e2eSdk(owner)).order.create({ body: { total_in_cents: 9990 } }),
      201,
    )
    const console = createConsole(e2eSdk(stranger))
    const path = { order_id: orderCreated.order_id }

    expectFailure(await console.order.get({ path }), 404, 'order.not_found')
    expectFailure(await console.order.update({ body: { note: 'Mine' }, path }), 404, 'order.not_found')
    expectFailure(await console.order.cancel({ path }), 404, 'order.not_found')
  })

  describe('the critical flow', () => {
    const tenant = useTenant(() => testRun())

    // after every deploy, prd included: it signs in and reads
    smoke('lists the orders of a tenant to its owner', async () => {
      const signedIn = await ownerOf(tenant)

      expectSuccess(await createConsole(e2eSdk(signedIn)).order.list({}), 200)
    })
  })
})
```

**E2E — an asynchronous flow, end to end, read until it shows:** `[TST-16, TST-17]`

```typescript
smoke('invites a person, who receives the link', async () => {
  const email = testRun().address('invitee')

  expectSuccess(await createConsole(e2eSdk(owner)).invitation.create({ body: { email, role_id: role.role_id } }), 201)

  const sent = await eventually(
    () => testRun().lastMessage(email, 'invitation'),
    (message) => message !== undefined,
    { what: 'the invitation in the mailbox of the run' },
  )

  expect(sent?.link).toContain('/invitation?token=')
})
```

**E2E — a scheduler: invoke its Lambda, read the chain to its end, twice:** `[TST-1, TST-6, TST-8, TST-16, TST-L1]`

```typescript
// apps/workers/e2e/domains/shipping/schedulers/warn-pickup-ending.e2e.test.ts
const handlers = createHandlerInvoker({
  handlers: {
    'shipping.warn-pickup-ending': { domain: 'shi', handler: 'WarnPickupEndingHandler', source: 'schedule' },
  },
  project: 'acme',
  stage: workersStage(),
  target: 'stage',
})

smoke.runIf(outsideProduction())('warns the customer whose pickup window ends within the hour, once', async () => {
  const now = Date.now()
  const [ending] = await run.seed<{ shipment_id: string }>('shipping_shipment', [
    { pickup_ends_at: new Date(now + 40 * MILLISECONDS_PER_MINUTE), organization_id: tenant.organization_id, user_id: ana.user_id },
  ])
  const [later] = await run.seed<{ shipment_id: string }>('shipping_shipment', [
    { pickup_ends_at: new Date(now + 5 * MILLISECONDS_PER_HOUR), organization_id: tenant.organization_id, user_id: bruno.user_id },
  ])
  const scope = { organization_ids: [tenant.organization_id] }

  const first = await handlers.invoke('shipping.warn-pickup-ending', { scope })
  expect(first.status).toBe('succeeded')

  await eventually(
    () => run.lastMessage(ana.email, 'shipping.pickup_ending'),
    (message) => message !== undefined,
    { what: "Ana's pickup-ending notice" },
  )

  const second = await handlers.invoke('shipping.warn-pickup-ending', { scope })
  expect(second.status).toBe('succeeded')

  const toAna = await run.messagesTo(ana.email)
  const toBruno = await run.messagesTo(bruno.email)
  expect(toAna.filter((message) => message.template === 'shipping.pickup_ending')).toHaveLength(1)
  expect(toBruno.filter((message) => message.template === 'shipping.pickup_ending')).toHaveLength(0)
  expect(await run.readRow('shipping_shipment', later.shipment_id)).toMatchObject({ warned_at: null })
  expect(await run.readRow('shipping_shipment', ending.shipment_id)).not.toMatchObject({ warned_at: null })
})
```

The scheduler runs on the emulator's Lambda and publishes one work message per
shipment; the consumer behind the bus sends the notice; the test reads the inbox
as a person would. The second run finds Ana already warned, and Bruno's shipment
— five hours away — is never touched.

**E2E — a consumer: fire its trigger, read the effect from the outside:** `[TST-1, TST-6, TST-8, TST-16, TST-L1]`

```typescript
const invocation = await handlers.invoke('billing.mark-overdue', {
  payload: { invoice_id: invoice.invoice_id },
})
expect(invocation.status).toBe('succeeded')

await eventually(
  () => api.get('/api/v1/console/invoices').query({ status: 'overdue' }).set('Authorization', bearer),
  (answer) => answer.body.meta.total_items > 0,
  { what: 'an overdue invoice of the run' },
)
```

**No test — a declaration-only file (imports, types, `declare module`, a single data-only `define*(…)`):** `[TST-19]`

```typescript
// ✅ storage.contexts.ts, with no storage.contexts.test.ts — nothing in it decides anything
import { defineStorageContexts, type InferStorageContexts } from '@turystack/nestjs-storage/contract'
import { mebibytes } from '@turystack/units'

import { PERMISSION } from '@acme/iam'

const { customer } = PERMISSION

export const storageContexts = defineStorageContexts({
  user_avatar: {
    accept: 'image',
    maxSizeBytes: mebibytes(5),
    owner: 'user',
    upload: { member: customer.profile.update },
    visibility: 'public',
  },
})

declare module '@turystack/nestjs-storage' {
  interface StorageContextMap extends InferStorageContexts<typeof storageContexts> {}
}
```

### ❌ Never do

```typescript
// ❌ [TST-4] copying the it per value instead of it.each (multiple inputs)
it('rejects 0', () => {})
it('rejects -1', () => {})

// ❌ [ARC-TST-3] Map store / hidden seed routing by id
const store = new Map(); order.findById = (id) => store.get(id)

// ❌ [ARC-TST-3] building the entity by hand instead of using the factory
const order = new OrderEntity({ id: '1', /* ...all the fields */ })

// ❌ [TST-3] duplicating the logger spy / seed reset in the spec (it comes from the shared setup)
beforeEach(() => vi.spyOn(LoggerService.prototype, 'log'))

// ❌ [TST-5] the repository a database case boots, replaced — it proves the mock's query
withDatabase({ providers: [CreateOrderUseCase, { provide: getRepositoryToken('order'), useValue: orderRepository }], tables })

// ❌ [TST-5] a third party reached from a file with database cases — mock its port
await fetch('https://api.stripe.com/v1/customers')

// ❌ [TST-10] a domain that injects repositories with no database case and no global setup calling testDatabase
// ❌ [TST-10] a use-case that injects a repository whose own .test.ts only fakes it — a sibling's database cases do not count

// ❌ [TST-L1 · TST-19] a second test file for the same business file — its cases go to the one .test.ts
// create-order.integration.test.ts · vitest.integration.config.ts · "test:integration" · a coverage merge

// ❌ [TST-11] an E2E writing outside its run: a shared tenant, a row the cleanup cannot find
const organization = await sharedOrganization() // reused by every file

// ❌ [TST-12] a Stripe customer created for a test tenant without metadata.e2e_run_id, and no cleaner

// ❌ [TST-15, EVT-13] an update spec with only the happy path — the request that changes nothing is never proved to write and publish nothing
// ❌ [ENT-L4] an untracked mock returned by the read — isDirty() throws UntrackedEntityError; trackEntity(mockRole()) is the loaded row
roleRepository.findByIdOrThrow.mockResolvedValueOnce(mockRole())

// ❌ [TST-6] a mock in e2e (e2e has NO mocks — it calls the real entry point)
order.findById = vi.fn()

// ❌ [TST-7] e2e without isolating state between tests / hitting a database that is not a test one

// ❌ [TST-24] a rule through HTTP — cancel-order.test.ts asserts order.already_shipped, in milliseconds
it('refuses to cancel a shipped order', async () => {
  expectFailure(await console.order.cancel({ path }), 409, 'order.already_shipped')
})

// ❌ [TST-24] the same case in console, management and backoffice — a second audience proves only its wiring
// ❌ [TST-24] a 401 and a 403 per controller — e2e/console/access.e2e.test.ts sweeps every operation of the document
// ❌ [TST-24] a page size, a sort, a name too long, an empty list — the database cases and the schema's own
// ❌ [TST-24] an E2E deleted before the use-case asserts the same code — the proof moves first, then the E2E leaves

// ❌ [TST-9] a unit spec of a controller — controllers/console/iam/session/session.controller.test.ts
// what it proved (public route, custom method, body refused) moves into e2e/console/iam/session.e2e.test.ts

// ❌ [TST-18] the E2E inside src, beside the controller — it ships with the code it tests
// src/controllers/console/iam/session/session.controller.e2e.test.ts · src/e2e/e2e.harness.ts

// ❌ [TST-19] a business file with no test of its own because an E2E goes through it
// src/testing/iam-test-tenant.factory.ts, with no iam-test-tenant.factory.test.ts

// ❌ [TST-19] a define*(…) file skipping its test while it also holds logic — a helper, a computed constant, a branch in the data
export const storageContexts = defineStorageContexts({ /* … */ })
export function contextOf(key: string) { return storageContexts[key as keyof typeof storageContexts] } // storage.contexts.test.ts is owed
export const storageContexts = defineStorageContexts({ user_avatar: { maxSizeBytes: process.env.LARGE ? mebibytes(10) : mebibytes(5) } }) // a branch: the test is owed

// ❌ [TST-19] the E2E report merged into coverage — a use-case reaches 85% with no test of its own
// vitest run --merge-reports … e2e.json --coverage

// ❌ [TST-11] a hand-declared is_test, or a route writing it — the schema adds it, the repository stamps it
is_test: schema.boolean().notNull().default(false)
await this.organizationRepository.insert({ ...input, is_test: true })

// ❌ [TST-6] an E2E reaching inside the app: a module, a repository, the database
app.get<Repository<'user'>>(getRepositoryToken('user')).updateById(id, { password_hash: null })
// the state goes through the test audience instead: run.changeRow('user', id, { password_hash: null })

// ❌ [TST-14] a test of structure in the project — the gate runs it
// src/config.schema.test.ts · src/contract.test.ts · src/scenarios.e2e.test.ts · src/i18n/messages.test.ts

// ❌ [TST-15] named for the code, asserting the call
it('should call roleRepository.save', () => { expect(roleRepository.save).toHaveBeenCalled() })

// ❌ [TST-21] a case that passes because it never ran
if (!process.env.TEST_DATABASE_URL) return

// ❌ [TST-22] a failure staged and never shown to have happened — rename `refund` and it still passes
paymentGatewayPort.refund.mockRejectedValueOnce(new Error('down'))
expect((await execute()).status).toBe('paid') // ✅ …and expect(paymentGatewayPort.refund).toHaveBeenCalledOnce()

// ❌ [TST-23] opening the class
expect(client._runtime.retries).toBe(2)

// ❌ [TST-16] a time instead of the effect
await new Promise((resolve) => setTimeout(resolve, 2000))

// ❌ [TST-17] a stage suite apart from the controllers' (e2e/<domain>/*.e2e.ts), a case behind
// it.runIf(onLocalTarget), or a file the stage configs leave out — the test audience hands every run its operator
// exclude: LOCAL_TARGET_ONLY

// ❌ [TST-L5] a local copy of what the library ships for tests
// src/support/iam.test-utils.ts
function fake<Table extends string>() { /* … */ }
const clockService = { now: () => fixedNow } as ClockService

// ❌ [PRJ-9] a config or a setup under src/
// src/test/vitest.setup.ts · src/e2e/e2e.setup.ts · src/e2e/e2e.local.ts

// ❌ [TST-18] an exemption in the contract that ships — it goes to apps/api/e2e/scenarios.exempt.ts
// src/contract/contract.ts: unreproducibleScenarios: [...]
```

> ⚠️ During feature delivery, domain tests are **deferred** — validate with `typecheck` + `biome`; the standards above apply once the tests are written.

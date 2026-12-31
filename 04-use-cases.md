# Use Cases

**Concept.** A use-case represents one application operation. It coordinates
existence, invariants, persistence, integrations and events without knowing
about HTTP, queues or the runtime. It does one thing. An operation made of
several is an **orchestrator** when they are all of one domain, and a **flow**
when they cross domains — never a use-case that calls another.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an `ARC-…` law is
> cited and never restated: `turystack-backend-pattern` › *How a section is
> written*.

---

**Rules defined here:** `UC-1` · `UC-2` · `UC-3` · `UC-4` · `UC-6` · `UC-7` ·
`UC-8` · `UC-9` · `UC-10` · `UC-11` · `UC-12` · `UC-13` · `UC-14` · `UC-15` ·
`UC-16` · `UC-17` · `UC-18` · `UC-19` — the law is the *Invariants*
table below; every ❌ item cites the id it violates.

**Retired ids:** `UC-5` — retired, not renumbered. A review or commit citing
one points at a rule that no longer exists; the number is never reused.

## 🌐 Generic pattern (portable — stack-independent)

### Invariants (the law the gates enforce)

| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| UC-1 | One operation = one class = one public `execute(input, options?)`; a query is a use-case too | constitutional | `gate:use-case-shape` | Example / ❌ |
| UC-2 | Input shape is validated at the boundary; the use-case never revalidates format | constitutional | `manual` | Validation ladder / ❌ |
| UC-3 | Existence and ownership are proven before the rule; absence raises the domain's typed error | constitutional | `manual` | Validation ladder / ❌ |
| UC-4 | A business rule is protected by an entity guard/mutation, never by an `if` copied into the use-case | constitutional | `gate:no-rule-in-use-case` | Example / ❌ |
| UC-6 | The return is an entity, a collection/page of entities or nothing — never a database row or a transport DTO | constitutional | `manual` | Example / ❌ |
| UC-7 | One problem, one strategy: a computation two operations need is a use-case of its own, or a rule of the entity both load, composed by the orchestrators that need it; never a private method copied per operation | constitutional | `manual` | Why UC-7 / ❌ |
| UC-8 | One context per use-case: it lives in `use-cases/{context}/` and injects only that context's tables — the table named as the context and its join tables (`role` owns `role_permission`; `user` and `user-social-identity` both own `user_social_identity`); a write that reaches another context is an orchestrator (a flow, when the context is another domain's), under `@Transactional()` when it is atomic | constitutional | `gate:use-case-own-context` | Contexts / ❌ |
| UC-9 | A read is one SQL statement that answers complete, through the context's repository with `with` — each relation, another domain's included (`REP-10`), hydrated as its entity at any depth, or only the `columns` the screen shows as a typed plain object. What a join cannot bring is a fixed number of statements, by the ids of the page, never one per row. No query runs in a loop to gather information, directly or through a helper, and nothing is filtered, sorted, counted or summed in memory over rows the database returned whole. A write may loop over the few rows one action fixes (a purchase's lines), in its transaction; a set that grows without limit is one batch statement or an event per item | constitutional | `gate:no-read-in-loop` · `manual` | Contexts / ❌ |
| UC-10 | Variants of one operation are its parameters, never sibling use-cases: `list-organizations({ member_id?, kind? })`, `revoke-sessions({ user_id, session_id?, keep_session_id? })`, `create-otp({ purpose, target })`; a write across contexts is never a `create-x-with-y` use-case — it is the orchestrator over each context's create; the scope is never an optional parameter — on a table without readers, a read that serves two scopes types them as a union with one required (`{ organization_id } \| { user_id }`, `SCP-6`); on a table with readers the scope is the reader in `options` (`UC-14`) | constitutional | `manual` | Contexts / ❌ |
| UC-11 | A use-case that changes state runs one order: prove existence, scope and the origin state through the entity's guard; call the external adapters, outside any transaction; write and publish its event in one transaction (`EVT-3`, `ARC-CON-5`) — its own, or the one every caller already opened; return the updated entity. An edit that changed nothing stops before the write and returns the entity as loaded (`EVT-13`). It holds that sequence and nothing else — the rule is the entity's (`UC-4`), a composition the orchestrator's | constitutional | `gate:publish-in-transaction` · `manual` | Validation ladder / ❌ |
| UC-12 | An entity mirrored at a provider changes state only after the provider confirms. **Default — provider before the write**: validate → adapter → write and publish in one short transaction → return, so the response already carries the final state. **When the scenario asks for it** — a slow or unreliable provider, or one that only confirms by webhook — the use-case writes the pending state its model declares and publishes, and a consumer (or the confirming webhook) calls the provider and writes the final state. Never written first and undone on failure; a write that fails after the provider confirmed is completed, never undone — the call is repeatable (already done is a success) and the provider's webhook settles the row | constitutional | `manual` | Mirrored at a provider / ❌ |
| UC-13 | One verb per intention, from the verb table, across the use-case, the orchestrator, the route's `operationId` and the hook: `Create<Entity>`, `Get<Entity>` (absent throws) / `Find<Entity>` (absent is `undefined`), `List<Entities>` (paged), `List<Entities>By<Field>` (every row whose field holds one of the values asked, unpaged — never a `Find`, which reads one), `Update<Entity>`, `Change<Entity><Attribute>` (one attribute with its own rule), `Delete<Entity>`, a state transition by a domain verb of the allowlist (the skill's, plus the project's root `package.json` › `turystack.lifecycleVerbs`), `Add<X>To<Y>`/`Remove<X>From<Y>` only for a relation, an action the person names (`InviteMember`, `SignUp`) only in an orchestrator. A read verb (`Get`, `Find`, `List`) never writes nor publishes: a read that finds what must be written answers it, and the orchestrator calls the write's own use-case. An action the person names is a flow's too. The class ends in `UseCase`, `Orchestrator`, `Flow` or `Step`, the file is `<verb>-<entity>.use-case.ts`, `.orchestrator.ts`, `.flow.ts` or `.step.ts` in the folder `<verb>-<entity>/` | constitutional | `gate:operation-naming` | Naming / ❌ |
| UC-14 | An operation is `execute(input, options?)`: `input` carries only business data; how it runs travels in `options` — `lock?: 'update'` and `reader` (the `Reader` of `@turystack/nestjs-context`) — and is passed on as it came; no `lock` or `reader` in the input's type nor in the first argument of a call (`execute({ … }, { reader })`) | constitutional | `gate:use-case-options` · `gate:controller-reader` · `manual` | Reader and options / ❌ |
| UC-15 | A step is received by two flows or more: it is born at its second use, and until then its lines are the flow's | constitutional | `gate:step-reused` | Flows and steps / ❌ |
| UC-16 | `domains/~orchestration` only composes: `flows/`, `steps/`, `index.ts` and `support/<name>.providers.ts` (its tests' helpers in `support/test/`) — no table, entity, port, adapter, use-case, topic, helper nor `Repository` | constitutional | `gate:orchestration-only-composes` | Flows and steps / ❌ |
| UC-17 | Every use-case, orchestrator and flow has a caller outside its folder: a route, a handler, another operation or a seed. One only its tests, the barrel and the providers list name is deleted | constitutional | `gate:operation-called` | ❌ |
| UC-18 | A record that must exist is read by its id with `findByIdOrThrow(id, notFound, { reader, lock, with })`, `notFound` being the domain's own error; never a find followed by `if (!record) throw`. `findById` is for the read whose absence is an answer; an id plus another condition is `findFirstOrThrow` | constitutional | `gate:find-by-id-or-throw` | A record by its id / ❌ |
| UC-19 | A delete returns the deleted record, as the repository answered it (`const productDeleted = await this.productRepository.softDeleteById(…)`): the caller announces and answers from it, never from the row read before the delete | constitutional | `gate:delete-returns-record` · `manual` | A record by its id / ❌ |

Ids are stable across versions; a gap is a law that moved to the constitution.

**Why UC-1 and not a service with many methods.** A class per operation is what
makes the dependency list of that operation visible. An `OrderService` with
eight methods carries the union of eight dependency sets, so a handler that runs
one of them is forced to register all eight (`ARC-TOP-3`), and no reader can
tell which of the eight actually uses the publisher.

**Why UC-7 makes a shared computation one owner.** Two operations that solve
one problem privately end up with two answers: sign-up looped `base`,
`base-1`… `base-49` for a free organization slug, while the social sign-in
appended the last twelve characters of the user id — the same organization
named two ways depending on the button pressed. The slug is now one rule with
one owner: `Organization` holds the retry and the attempts live in
`organization.constants.ts`, `organization/create-organization` is the one
operation that inserts an organization, and `sign-up` and
`sign-in-with-provider` are orchestrators that call it (`ARC-LAY-9`). The
insert still catches `organization_slug_key` and retries or answers `409`, or
the race brings back the old `500`. A slug that collides where the name is the
user's choice (a workspace slug, a role key) is not this case — there the
duplicate is the user's error, `already_exists`. The law stays `manual`: two
strategies for one problem do not share a shape a gate can match.

**Why UC-8 holds a use-case to one context.** A use-case that injects the
organization, workspace and membership repositories to found a tenant is three
writes with three rules in one class, and the next operation that needs only
the membership copies the third of them. Filed by context and limited to its
repository, each write exists once — `organization/create-organization`,
`workspace/create-workspace({ is_default })`,
`membership/create-membership({ role_key })` — and founding a tenant is the
orchestrator that composes them in one transaction. The gate reads it from the
folder: context `c` owns table `c` and every join table `c_<x>` or `<x>_c`
(`role` owns `role_permission`; `user` and `user-social-identity` both own
`user_social_identity`), and any other table a use-case injects is a finding.

**Why UC-9 reads a screen in one statement.** The member list read the
memberships, then each member's user, then each role, by id, through a helper
that injected three repositories: fifty rows, a hundred and one queries. The
library answers a relation with `with` in the same statement — the entity
carries the relations at any depth, and `columns` on a relation returns a
plain object typed by what it picked — so the screen's read is the context's
repository and one call. A total made by adding up a `findMany` is the same
mistake turned around: one query, and the whole business travels to answer one
number.

**Why UC-10 takes parameters instead of variants.** `list-own-organizations`
and `list-platform-organizations` were one query with one `where` more;
`end-session`, `revoke-session` and `revoke-other-sessions` one update with a
different filter. Each variant is a copy that drifts. A parameter that narrows
the same read or write — a filter, the session to keep — is the operation's
input; a parameter that switches on a second responsibility is not a variant,
it is the flag `ARC-LAY-10` refuses. The tenant scope stays required wherever
the table has one (`turystack-modeling-pattern` › `SCP-6`):
`list-organizations` narrows the tenant table itself by `member_id`, and
`list-memberships` takes `{ organization_id } | { user_id }` — one of the two,
always present, never both absent. That is the shape for a table without
readers; on a table more than one audience reads, the scope is the reader the
entrypoint builds, required by the repository (`REP-13`).

**Why UC-14 keeps the reader and the lock out of the input.** The input is the
business data a port, a mapping, a mock and a request share. Mixed into it,
`reader` and `lock` rode every one of them as if they were data: a controller
spread a body over the input and the reader with it, a port declared a field
the contract never had, and the repository's `reader` option read
`input.reader`, which nothing typed. In `options` they say how the operation
runs — whose rows it may see, whether it holds them — and the caller decides
both: the controller builds the reader from the session, a consumer or a
scheduler passes `systemReader()`, and an orchestrator that must hold a row
across its steps passes `lock: 'update'` to the use-case that reads it.

**Why UC-6 refuses to return a row.** A database row is the persistence format;
handing it to a caller makes the storage schema part of the operation's
contract, and every consumer becomes a reason not to change a column.

**Why UC-11 fixes the order.** Every action of the product has the same
anatomy, so its use-case has the same five steps, and a reader finds the
action's rule in the entity, its provider call in the adapter and its effects
in the consumers of its event. A use-case that also sends the e-mail, writes
the audit row or decides a rule with an `if` has stopped being the action and
become the business process, and the next action copies the half it needs.
The write and its event share one transaction because an event published
outside one skips the outbox: a crash between the two loses it for good
(`ARC-CON-5`). `gate:publish-in-transaction` reads it.

**Why UC-12 waits for the provider.** A subscription marked `canceled` before
the provider answered is a buyer who keeps being charged while the screen
says otherwise, and the compensation that "fixes" it later is a second write
nobody tests. The provider is the authority on its own state, so the local row
follows it: the call first, the write after its answer. When the provider
answers later, by webhook, the row holds the pending state its model declares
until the webhook confirms. Gate planned: `adapter-before-write` — a use-case that
calls an adapter after its repository write is a finding.

**Why UC-13 holds one verb per intention.** The IAM domain had five words for
"make one": `AddRole`, `IssueInvitation`, `RegisterUser`, `found-organization`,
`CreateWorkspace` — and three for "remove one": `DiscardOrganization`,
`RemoveMembership`, `DeleteRole`. A reader looking for the operation that
creates a role had to know which synonym this context picked, and the route,
the use-case and the hook each picked again (`POST roles` → `AddRole` →
`usePostConsoleRoles`). One table answers all of them, and a class without its
suffix (`CreateRole` beside `CreateRoleOrchestrator`) never leaves a reader
guessing which layer it is.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-LAY-4` | An action that crosses modules is a flow; a read joins. | a domain imports no `*UseCase` nor `*Orchestrator` of another domain, types included, and nothing of `@acme/orchestration`; a flow of `domains/~orchestration` calls both. Another domain's rows enter a read by a relation (`REP-10`). Inside the domain, another context's table is written through its use-case, in an orchestrator (`UC-8`) |
| `ARC-LAY-9` | An operation never calls another operation; composing is its own layer. | a use-case injects no operation; an orchestrator injects its domain's use-cases; a flow, use-cases and orchestrators of any domain and steps; a step, use-cases and orchestrators of any domain — a compensated one creates `new Saga('<Operation>')` inside `execute`, per execution, never as a provider |
| `ARC-LAY-10` | A read, a write and a rule exist in one operation; reuse composes, never copies. | list the domain's `use-cases/` before writing one; an existing query is called through an orchestrator or a flow, never written again |
| `ARC-CTR-8` | One list grammar at every edge; only param → column is translated. | the list use-case maps each param to its column and calls `findPage`; values pass as parsed |
| `ARC-CON-1` | Every write declares its strategy. | `@Transactional()`, explicit compensation, or persist → publish |
| `ARC-CON-3` | A transaction is never held open across an external call. | the port is called in an `execute` with no `@Transactional()`; the write and the publish are a private method that has it (`UC-12`) |
| `ARC-CON-5` | An event is emitted only after the write commits. | `publisherService.publish` right after the write, inside the same `@Transactional()` method: the outbox holds the event until the commit |
| `ARC-OBS-4` | An error is logged once, at the highest boundary. | the use-case rethrows; the filter logs |
| `ARC-TOP-3` | An app registers only the closure it consumes. | the handler registers this use-case, not the domain's whole provider set |

### Validation ladder

Inside `execute`, preserve the order (`UC-11`):

1. fetch by PK/FK and prove existence (`UC-3`);
2. prove the ownership/scope that IAM did not resolve;
3. prove the origin state through the entity's guard (`UC-4`);
4. call the external adapters — outside any transaction (`ARC-CON-3`), and
   before the write when the entity is mirrored at the provider (`UC-12`);
5. run the entity's mutation and persist, inside `@Transactional()`;
6. publish the event right after the write, in that same transaction — it is
   recorded in the outbox and leaves after the commit (`EVT-3`, `ARC-CON-5`);
7. return the updated entity (`UC-6`).

A step the action does not need is skipped, never reordered: a cancel with no
provider has no step 4. What the action causes elsewhere — the e-mail, the
audit row, the search index — is not a step here: each is a consumer of the
event (`EVT-4`).

Structural validation (required, enum, format, length) belongs to the
controller/handler schema. The HTTP category is a server-side translation; the
use-case throws typed application errors.

### Consistency choice

```text
one write and no event (bookkeeping, `EVT-9`)
└── normal operation

one write and its event
└── declarative transaction in the use-case — `@Transactional()` joins the
    caller's, so an orchestrator over it still commits once

multiple writes to the same database
├── inside one use-case → declarative transaction in the use-case
└── across use-cases    → declarative transaction in the orchestrator or the flow

entity mirrored at a provider
└── provider confirms → short transaction: write + event (UC-12)

two or more undoable effects, at least one outside the database
└── explicit saga/compensation

non-reversible, asynchronous or retry-prone external effect
└── persist state → publish event → idempotent handler runs the effect
```

The saga belongs to the operation's flow, not to a mandatory global folder:
inside one use-case when one use-case owns every step, in the orchestrator or the
flow when the steps are separate use-cases.

When using compensation:

1. persist the source of truth;
2. record how to undo it immediately;
3. run the external effect;
4. persist the external identifier/result;
5. on failure, compensate and rethrow.

Compensation covers a step of another resource. The state of an entity mirrored
at a provider is never written before the provider confirms and undone after
(`UC-12`); the saga's first persist, there, is the pending state.

Do not hold a database transaction open during external I/O (`ARC-CON-3`).

---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack)

### Allowed dependencies

- The repository of its context — the table in the token, the type's full
  name in the field (`PRJ-8`):
  `@InjectRepository('order') private readonly orderRepository: Repository<'order'>`
  (`05-repositories.md`, `UC-8`). Hydration, soft delete and not-found come
  with it; the context's relations come with `with`.
- A service offered directly by a Turystack lib — `ConfigService` to read a
  link's base URL the event carries — and `NotificationService`, whose `send`
  publishes the operation's notification after the commit, never awaited and
  never delivered here (`EVT-4`, `EVT-10`).
- A port of the domain (`src/ports/<name>/<name>.port.ts`, injected by its `Symbol`) for a
  provider outside the system no lib covers — the provider an action confirms with
  (`UC-12`). Never the adapter behind it: nothing under `adapters/` is
  imported by a use-case (`ARC-LAY-2`, `07-adapters.md`).
- A publisher for events after success — every use-case that changes state
  has one (`EVT-3`).

Do not inject the request, the response, a transport decorator, the repository
of another context or another domain (`REP-10`) — or any use-case, of this
domain or another (`ARC-LAY-9`). Needing another context's write, or another
use-case, is the signal that the operation is an orchestrator; needing another
domain's write or operation, that it is a flow. What a rule decides on and
another domain knows — the plan's limit, the product, the place — arrives in
the `input`, and the rule over it stays here. What a read only shows, filters or
orders by comes in its own statement (`UC-9`).

Compensation — inside one use-case, or across use-cases in an orchestrator or a
flow — uses `@turystack/saga`, never a hand-rolled one (`ARC-LAY-8`). The saga is the
compensation mechanism; the orchestrator is the class that composes the steps.

### Compensation with `@turystack/saga`

`Saga` is a plain class, not a Nest provider: nothing injects it. Each
execution creates its own — `new Saga('<Operation>')` — because the
compensations it records belong to that run alone; a saga shared through the
container would undo another request's steps. Its API is three calls:
`addCompensation(fn)` right after a step succeeds, `rollback()` on failure
(compensations run last-in first-out), and the constructor's optional second
argument, a logger with `debug` and `error`.

```typescript
import { Saga } from '@turystack/saga'

@Injectable()
export class OpenStoreOrchestrator {
  constructor(
    private readonly createStoreUseCase: CreateStoreUseCase,
    private readonly removeStoreUseCase: RemoveStoreUseCase,
    private readonly publishSiteUseCase: PublishSiteUseCase,
    private readonly unpublishSiteUseCase: UnpublishSiteUseCase,
    private readonly attachStoreSiteUseCase: AttachStoreSiteUseCase,
  ) {}

  async execute(input: OpenStoreInput): Promise<Store> {
    const saga = new Saga('OpenStore')

    try {
      const storeCreated = await this.createStoreUseCase.execute(input)
      saga.addCompensation(() => this.removeStoreUseCase.execute({ store_id: storeCreated.store_id }))

      const sitePublished = await this.publishSiteUseCase.execute({ store_id: storeCreated.store_id })
      saga.addCompensation(() => this.unpublishSiteUseCase.execute({ site_id: sitePublished.site_id }))

      return await this.attachStoreSiteUseCase.execute({
        site_id: sitePublished.site_id,
        store_id: storeCreated.store_id,
      })
    } catch (error) {
      await saga.rollback()

      throw error
    }
  }
}
```

The order is the five steps of *Consistency choice*: persist the source of
truth, register its undo at once, run the external effect, register its undo,
persist the result; on failure compensate and rethrow (`ARC-DEL-5`). The
orchestrator carries no `@Transactional()`: a step calls a provider, and a
transaction never stays open across it (`ARC-CON-3`) — each use-case commits its
own write, and the saga is what makes the sequence whole.

**Saga, provider first, or event — the choice.**

```text
the entity is mirrored at the provider (a subscription, a connected account, a refund)
└── provider first, then the transaction (UC-12) — nothing was written before
    the provider confirmed, so there is nothing to compensate

two or more effects on other resources, each reversible, in one request,
and the caller needs the final result now
└── saga

the effect is irreversible, slow, or confirmed later (a charge reconciled by
webhook, an e-mail)
└── persist the state → publish → idempotent handler, with a retry routine;
    a pending or open state is a valid state, not debris to undo
```

`rollback()` logs a compensation that fails and goes on with the next one, so a
compensation that must not be lost — a refund of a captured charge — is not a
saga step: it is an event whose handler retries until it succeeds.

### Example

```typescript
import {
  InjectRepository,
  type Repository,
  Transactional,
} from '@turystack/nestjs-database'
import { eventIdentifier } from '@turystack/nestjs-events'
import { PublisherService } from '@turystack/nestjs-events/publisher'

import { OrderCancelled } from '@repo/events'

export type CancelOrderInput = {
  order_id: Order['order_id']
  organization_id: Organization['organization_id']
}

@Injectable()
export class CancelOrderUseCase {
  constructor(
    @InjectRepository('order') private readonly orderRepository: Repository<'order'>,
    private readonly publisherService: PublisherService,
  ) {}

  @Transactional()
  async execute(input: CancelOrderInput) {
    const order = await this.orderRepository.findByIdOrThrow(
      input.order_id,
      () => new orderExceptions.notFound({ resource_id: input.order_id }),
    )

    order.checkIfBelongsToOrganization(input.organization_id)
    order.cancel()

    const orderCancelled = await this.orderRepository.update(order)

    this.publisherService.publish(OrderCancelled, orderCancelled)

    return orderCancelled
  }
}
```

The order of the calls is the ladder: absence raises the domain's typed error,
passed in the call (`UC-3`); the entity's `cancel` runs its guard and assigns
the status, and `update(order)` writes that field back, conditioned on the
version the order was read at (`REP-12`); the publish is written right after
the write and leaves after the commit, never inside the transaction
(`ARC-CON-5`, `EVT-9`).

### A record by its id

One call reads the record that must exist and raises the domain's error
(`UC-18`); one write deletes it and hands it back (`UC-19`):

```typescript
@Transactional()
async execute(input: DeleteProductInput, options: DeleteProductOptions): Promise<Product> {
  const product = await this.productRepository.findByIdOrThrow(
    input.product_id,
    () => new catalogExceptions.productNotFound({ resource_id: input.product_id }),
    { lock: 'update', reader: options.reader },
  )

  product.checkIfCanDelete()

  const productDeleted = await this.productRepository.softDeleteById(product.product_id, { reader: options.reader })

  this.publisherService.publish(ProductDeleted, productDeleted)

  return productDeleted
}
```

Another organization's product is absent to the reader, so it raises the same
404. On a table without readers the check after the read is
`checkIfBelongsToOrganization`, or the scope goes in the `where` of a
`findFirstOrThrow`. An orchestrator, a flow or a step calls
`get<Entity>UseCase`, never `find<Entity>UseCase` and a throw.

### Updating an entity

An `Update<Entity>` or `Change<Entity><Attribute>` use-case edits through the
entity and lets it say what changed (`ENT-10`). A request that changes
nothing — the form resent as it was — writes nothing, moves no `updated_at`
and publishes nothing (`EVT-13`):

```typescript
@Injectable()
export class UpdateRoleUseCase {
  constructor(
    @InjectRepository('role') private readonly roleRepository: Repository<'role'>,
    private readonly publisherService: PublisherService,
  ) {}

  @Transactional()
  async execute(input: UpdateRoleInput) {
    const role = await this.roleRepository.findByIdOrThrow(
      input.role_id,
      () => new iamExceptions.roleNotFound({ resource_id: input.role_id }),
    )

    role.checkIfBelongsToOrganization(input.organization_id)
    role.rename(input.name)

    const roleDirty = role.isDirty()

    if (!roleDirty) {
      return role
    }

    const roleChanges = role.changes()
    const roleUpdated = await this.roleRepository.update(role)

    this.publisherService.publish(RoleUpdated, {
      ...roleUpdated,
      changes: roleChanges,
    })

    return roleUpdated
  }
}
```

- The guard is `isDirty()`, after the edit and before the write — never a
  comparison of the input with the row written in the use-case.
- `changes` is taken **before** `update`: the entity comes back refreshed,
  with nothing left to report (`05-repositories.md` › *Writing an entity
  back*).
- An edit made on a stale read is refused by the write with a 409
  (`database.stale_record`); the use-case lets it through.
- An aggregate changed through another table — a role's permissions in
  `role_permission` — moves its root with `update(role, { touch: true })`, so
  the event's `identifier` is new (`EVT-7`). The entity does not track the
  child rows, so the guard is `if (!roleDirty && !grantsChanged)`, where
  `grantsChanged` compares the keys loaded with the keys asked, and the
  `permissions` entry of `changes` is that comparison's `before` and `after`
  beside `role.changes()` — never the input alone.

### Mirrored at a provider

A subscription the provider charges is the provider's state first. The
use-case proves the cancel is allowed, asks the provider, and writes only
what the provider confirmed (`UC-12`). `execute` calls the provider with no
transaction open (`ARC-CON-3`); the write and its event are one short
transaction, in a private method (`ARC-CON-5`).

```typescript
@Injectable()
export class CancelSubscriptionUseCase {
  constructor(
    @InjectRepository('subscription') private readonly subscriptionRepository: Repository<'subscription'>,
    @Inject(PAYMENT_GATEWAY_PORT) private readonly paymentGatewayPort: PaymentGatewayPort,
    private readonly publisherService: PublisherService,
  ) {}

  async execute(input: CancelSubscriptionInput, options: CancelSubscriptionOptions) {
    const subscription = await this.subscriptionRepository.findByIdOrThrow(
      input.subscription_id,
      () => new billingExceptions.subscriptionNotFound({ resource_id: input.subscription_id }),
      { reader: options.reader },
    )

    subscription.checkIfCanCancel()

    await this.paymentGatewayPort.cancelSubscription({
      provider_subscription_id: subscription.provider_subscription_id,
    })

    return this.save(subscription, options)
  }

  @Transactional()
  private async save(subscription: Subscription, options: CancelSubscriptionOptions) {
    subscription.cancel()

    const subscriptionCanceled = await this.subscriptionRepository.update(subscription, { reader: options.reader })

    this.publisherService.publish(SubscriptionCanceled, subscriptionCanceled)

    return subscriptionCanceled
  }
}
```

No saga here: nothing was written before the provider answered, and nobody
wants the cancellation undone. When `save` fails after the provider confirmed,
the operation is completed: the person repeats it, the port answers "already
canceled" as a success, and the provider's webhook settles the row meanwhile.
A saga is for two or more effects that can each be undone (*Compensation with
`@turystack/saga`*).

A provider that refuses throws before the write, so the row never says
`canceled` while the buyer is still charged. A provider that confirms by
webhook has a second use-case: this one writes the pending state, and the
webhook's handler moves it to `canceled`. The buyer's e-mail and the audit row
are consumers of `SubscriptionCanceled`, never calls here (`EVT-4`).

### Reader and options

An operation takes two arguments: what it works on, and how it runs
(`UC-14`). The second is `options` — `reader`, who the operation reads for,
and `lock`, whether it holds the rows it reads. The entrypoint builds the
reader; every operation passes it on untouched; the table's repository turns
it into a filter (`05-repositories.md` › *Readers*, `REP-13`). The use-case
writes no visibility rule of its own, and the entity holds none (`ENT-11`).

```typescript
// domains/billing/src/use-cases/invoice/get-invoice/get-invoice.types.ts
import type { ReaderOf } from '@turystack/nestjs-context'

import type { Invoice } from '@/entities/invoice/invoice.types.js'

export type GetInvoiceInput = {
  invoice_id: Invoice['invoice_id']
}

export type GetInvoiceOptions = {
  lock?: 'update'
  reader: ReaderOf<'operator' | 'person' | 'system' | 'team'>
}
```

```typescript
// domains/billing/src/use-cases/invoice/get-invoice/get-invoice.use-case.ts
@Injectable()
export class GetInvoiceUseCase {
  constructor(
    @InjectRepository('billing_invoice') private readonly billingInvoiceRepository: Repository<'billing_invoice'>,
  ) {}

  async execute(input: GetInvoiceInput, options: GetInvoiceOptions) {
    return this.billingInvoiceRepository.findByIdOrThrow(
      input.invoice_id,
      () => new billingExceptions.invoiceNotFound({ resource_id: input.invoice_id }),
      { lock: options.lock, reader: options.reader },
    )
  }
}
```

One use-case serves every audience. What another reader may not see never
comes back: one row is `undefined`, so `findByIdOrThrow` throws the domain's
404 — another organization's invoice is indistinguishable from a missing one
(`UC-3`); a list is `[]`, a page is empty. There is no
`checkIfBelongsToOrganization` after the read and no `checkIfReadableBy` on
the entity: the filtered read is the proof. (The examples elsewhere in this
file that call `checkIfBelongsToOrganization` are tables one audience reads,
with no readers — `turystack-modeling-pattern` › `SCP-7`.)

**Who builds the reader, per entrypoint.** A controller builds it from the
session with `readerFromContext(context, audience)` of
`@turystack/nestjs-context`, naming the audience its folder serves; a
consumer, a scheduler and a script write the system out, `systemReader()`
(`{ kind: 'system' }`). The five kinds:

| Entrypoint | Reader | Sees (as the table declares it) |
|---|---|---|
| `controllers/console/…` — a member acting for an organization | `readerFromContext(context, 'team')` → `{ kind: 'team', organization_id }` | the organization's rows |
| `controllers/customer/…` — a person acting for themselves | `readerFromContext(context, 'person')` → `{ kind: 'person', user_id }` | their own rows |
| `controllers/backoffice/…` — the platform's operator | `readerFromContext(context, 'operator')` → `{ kind: 'operator' }` | usually every row |
| `controllers/public/…` — anyone, signed in or not | `readerFromContext(context, 'public')` → `{ kind: 'public' }` | what is published |
| `apps/workers` — a consumer, a scheduler; a CLI, a seed | `systemReader()` → `{ kind: 'system' }` | what the job needs |

`readerFromContext` never degrades and never makes up the system: with no
actor on a non-public audience — no context, a job, a request whose
authentication did not run — it throws, and so do a `team` session with no
organization and `operator` for a session that is not one. Read as `system`,
any of them would read everything; a job says it is the system by writing
`systemReader()`. A reader that arrives from outside — a queue message, an
argument someone else could shape — is parsed with `externalReaderSchema`
(`team`, `person`, `public` only), so nothing parsed becomes `system` or
`operator`; `readerSchema` (every kind) is for a message only the platform
writes. `systemReader()` and `readerSchema` never appear in a controller.

Each helper is typed by what it returns — `readerFromContext(context,
'team')` is `ReaderOf<'team'>`, `systemReader()` is `ReaderOf<'system'>` — so
an operation's `options.reader` names the kinds its table declares, and an
entrypoint that would pass an undeclared one (the public surface calling
`GetInvoiceUseCase`) does not compile.

**Team** — the console reads one invoice of the session's organization:

```typescript
// apps/api/src/controllers/console/billing/invoice/invoice.controller.ts
@Route({ method: 'GET', path: ':invoice_id', summary: 'Get Invoice', description: 'Reads an invoice.' })
@ACL('console:invoice.read')
async get(@Request(getInvoiceRequest) request: RequestInput<typeof getInvoiceRequest>) {
  const reader = readerFromContext(this.contextService.get(), 'team')

  return this.getInvoiceUseCase.execute({ invoice_id: request.pathParameters.invoice_id }, { reader })
}
```

**Person** — the customer app pages the person's own invoices; the list
use-case passes the reader to `findPage`, which applies it before the cursor:

```typescript
// apps/api/src/controllers/customer/billing/invoice/invoice.controller.ts
@Route({ method: 'GET', path: '', summary: 'List Invoices', description: 'Lists invoices.' })
@ACL('customer:invoice.read')
async list(@Request(listInvoicesRequest) request: RequestInput<typeof listInvoicesRequest>) {
  const reader = readerFromContext(this.contextService.get(), 'person')

  return this.listInvoicesUseCase.execute({ query: request.query }, { reader })
}

// domains/billing/src/use-cases/invoice/list-invoices/list-invoices.use-case.ts
async execute(input: ListInvoicesInput, options: ListInvoicesOptions) {
  return this.billingInvoiceRepository.findPage({
    filter: { status: input.query.status },
    pagination: input.query.pagination,
    reader: options.reader,
    sort: input.query.sort,
  })
}
```

**Operator** — the backoffice reads across organizations through the same
use-case; the choice to read every tenant is the reader's kind, written by
the backoffice's controller, never an optional scope (`turystack-modeling-pattern` › `SCP-6`):

```typescript
// apps/api/src/controllers/backoffice/billing/invoice/invoice.controller.ts
const reader = readerFromContext(this.contextService.get(), 'operator')

return this.listInvoicesUseCase.execute({ query: request.query }, { reader })
```

**Public** — a public surface reads what anyone may, signed in or not:

```typescript
// apps/api/src/controllers/public/store/store/store.controller.ts
@Public()
@Route({ method: 'GET', path: '', summary: 'List Stores', description: 'Lists stores.' })
async list(@Request(listStoresRequest) request: RequestInput<typeof listStoresRequest>) {
  const reader = readerFromContext(this.contextService.get(), 'public')

  return this.listStoresUseCase.execute({ query: request.query }, { reader })
}
```

**System** — a consumer or a scheduler has no session; it reads as the
system, and the table declares what the system sees:

```typescript
// apps/workers/src/domains/shipping/consumers/settle-shipping-label.handler.ts
@Handler('eventbridge-sqs', { event: InvoicePaid, where: { intent: ['shipping_label'] } })
class SettleShippingLabelHandler {
  constructor(
    private readonly settleShippingLabelUseCase: SettleShippingLabelUseCase,
  ) {}

  async execute(invoice: EventPayload<typeof InvoicePaid>) {
    return this.settleShippingLabelUseCase.execute({ invoice_id: invoice.invoice_id }, { reader: systemReader() })
  }
}
```

**The lock comes from the orchestrator.** A composition that decides on a row
and writes after it holds that row for its whole transaction. The orchestrator
owns the transaction, so it asks the use-case that reads the row for the lock,
in `options`, and passes its own reader on; the use-case hands both to the
repository, which locks only the rows that reader sees (`REP-11`):

```typescript
// domains/billing/src/orchestrators/invoice/register-counter-payment/register-counter-payment.orchestrator.ts
@Transactional()
async execute(input: RegisterCounterPaymentInput, options: RegisterCounterPaymentOptions) {
  const invoice = await this.getInvoiceUseCase.execute(
    { invoice_id: input.invoice_id },
    { lock: 'update', reader: options.reader },
  )

  const paymentCreated = await this.createPaymentUseCase.execute({
    amount_cents: invoice.amount_due_cents,
    invoice_id: invoice.invoice_id,
    method: input.method,
  })

  await this.markInvoicePaidUseCase.execute(
    { invoice_id: invoice.invoice_id, payment_id: paymentCreated.payment_id },
    { reader: options.reader },
  )

  return paymentCreated
}
```

A second payment at the same counter waits on the invoice row until the first
commits, then reads it paid, and the entity's guard refuses it. Without
`@Transactional()` on the orchestrator the repository refuses the lock: it
would end with its own statement and hold nothing.

**A limit takes an advisory lock in the use-case that counts.** "At most N
active products per plan" counts rows, and the row that would break it does not
exist yet — there is nothing for `lock: 'update'` to hold, and locking a parent
row of another context in the orchestrator, for the purpose, is a lock on a
stand-in (`REP-11`). The use-case that counts and inserts takes a transaction
advisory lock on (rule, scope) first (`05-repositories.md` › *Advisory lock*);
the plan's limit comes in the input, read by the orchestrator from its owner:

```typescript
// domains/catalog/src/use-cases/product/create-product/create-product.use-case.ts
@Transactional()
async execute(input: CreateProductInput, options: CreateProductOptions) {
  await advisoryLock(PRODUCT_LIMIT_LOCK, input.organization_id)

  const activeProducts = await this.productRepository.count({
    reader: options.reader,
    where: (fields, { and, eq }) =>
      and(eq(fields.organization_id, input.organization_id), eq(fields.status, 'active')),
  })

  Product.checkIfUnderPlanLimit(activeProducts, input.plan_limit)

  const productCreated = await this.productRepository.insert({
    name: input.name,
    organization_id: input.organization_id,
  })

  this.publisherService.publish(ProductCreated, productCreated)

  return productCreated
}
```

The rule keeps its own scope in `where` — the limit is the organization's,
whoever reads — and the reader still narrows it. The insert is not filtered
(nothing is read): its `organization_id` comes from the session through the
input (`ARC-SEC-1`). `PRODUCT_LIMIT_LOCK` is a constant in the entity's
`product.constants.ts` (`PRJ-12`).

- `options` is typed in the operation's `.types.ts` beside its input, as
  `{ lock?: 'update'; reader: ReaderOf<…> }`, the kinds the table declares —
  `lock` only on an operation a
  composition may ask to hold its rows. An operation over a table with no
  readers takes no `reader`: the repository refuses one there.
- The reader travels unchanged: an orchestrator passes `options.reader` to
  every use-case it composes; no operation builds, widens or swaps it. A
  composition that must read as the system (a cleanup an organization's
  action triggers) is a decision written in its own orchestrator.
- A use-case never reads the session: `ContextService` and
  `readerFromContext` belong to the entrypoint.
- `gate:use-case-options` reads the first parameter of every `execute` and
  every `.execute({ … })` call in `apps/`, `domains/` and `packages/`, and
  refuses a `lock` or a `reader` there; `gate:controller-reader` refuses
  `systemReader()` and `readerSchema` in `apps/*/src/controllers/**` — a
  controller builds the reader with `readerFromContext` and parses one from
  outside with `externalReaderSchema`.

### Contexts

A context is one aggregate of the domain, and its folder under `use-cases/` is
named as its folder under `entities/`. The repository a use-case injects is
its context's (`UC-8`):

```text
use-cases/membership/list-memberships/   @InjectRepository('membership')         ✓
use-cases/membership/list-memberships/   + @InjectRepository('user')             ✗ another context's table
use-cases/organization/create-organization-with-founder/                         ✗ three contexts in one write
orchestrators/user/sign-up/              create-user → create-organization
                                         → create-workspace → create-membership  ✓ one transaction
```

A screen's read stays in its context and is one statement (`UC-9`): the
context's repository, with `with` for every relation the screen shows. A
relation without `columns` arrives as its own entity, hydrated by its table's
registration at any depth; a relation with `columns` arrives as a plain object
typed by what it picked — what the screen shows, nothing more.

```typescript
@Injectable()
export class ListMembershipsUseCase {
  constructor(
    @InjectRepository('membership') private readonly membershipRepository: Repository<'membership'>,
  ) {}

  async execute(input: ListMembershipsInput) {
    const where = 'organization_id' in input
      ? { organization_id: input.organization_id }
      : { user_id: input.user_id }

    return this.membershipRepository.findPage({
      where,
      with: {
        role: { columns: { role_id: true, key: true, name: true } },
        user: { columns: { user_id: true, name: true, email: true } },
      },
      filter: { status: input.query.status },
      sort: input.query.sort,
      pagination: input.query.pagination,
    })
  }
}
```

One call answers the page: each membership is a `Membership` entity, and
`membership.user` is `{ user_id, name, email }` typed from the user's schema.
No loop of `findById`, no second repository, no helper that reads by id.

**Another domain's data comes the same way** (`REP-10`). Billing lists its
invoices with the organization of each, and only those of an active one:

```typescript
return this.billingInvoiceRepository.findPage({
  where: (_fields, { related }) =>
    related.organization.some((organization, { eq }) => eq(organization.status, 'active')),
  with: {
    organization: { columns: { name: true, organization_id: true } },
  },
  filter: { status: input.query.status },
  sort: input.query.sort,
  pagination: input.query.pagination,
  reader: options.reader,
})
```

The other domain's record travels as its Identity (`ARC-CTR-3`), and its table's
readers still apply to the `with` (`05-repositories.md` › *Readers*). Billing
injects no repository of IAM and calls none of its operations; renaming the
organization would be IAM's, through a flow.

**When no relation brings it** — rows of another store, a set that would
multiply the page — the number of statements is still written in the code: the
page, then one `List<Entities>By<Field>` (`UC-13`) over the page's ids, composed
by an orchestrator, or by a flow when the second is another domain's.

**A write loops only over what the action fixes.** The lines of one purchase are
a handful, and each may run its entity's guard inside the transaction:

```typescript
for (const line of order.lines) {
  line.reserve()
  await this.orderLineRepository.update(line)
}
```

The products of an organization are not a handful: `updateMany`, `insertMany`,
or an event per item whose consumer does one.

Variants of one operation are its parameters (`UC-10`). The IAM catalogue
shows the shape:

| One use-case | Replaces |
|---|---|
| `organization/list-organizations({ member_id?, kind? })` | the own and the platform lists |
| `session/revoke-sessions({ user_id, session_id?, keep_session_id? })` | end, revoke, revoke-others and a support helper |
| `otp/create-otp({ purpose, target })` | the sign-in code and the verification code |
| `membership/list-memberships({ organization_id } \| { user_id })` | an organization's members and a person's memberships — one scope, always present |
| `user/create-user({ …, social_identity? })` | the user and the social user |

- A use-case declares no schema (`PRJ-6`). Its input is an internal type in `{operation}.types.ts`, by indexed access on the aggregate's types, and shape validation already happened at the boundary (`UC-2`). A field the entity already has is never retyped as a bare `string`/`number`/`boolean` — `gate:derived-internal-type` refuses it (`SCH-1`); a closed set comes from the entity schema's enum, never a literal union written again. The domain imports nothing from the API, so an operation never types itself from a request of a route contract: the controller's parsed request is assignable to the internal type, and `tsc` proves it at the call.
- The input derives its types **and its names** from the canonical schemas/entities: each key is the schema key verbatim, never a re-cased restatement of it (`SCH-3`).
- In the TypeScript stack, let the return of `execute` be inferred; do not create
  a duplicate `CreateOrderOutput`.
- `publish` and `@Transactional` follow the API documented by their respective libs.

### Lists

A list is a use-case like any other read (`UC-1`), and it is the one place the
query meets the columns. The query shape lives in the route contract beside the
controller (`PRJ-6`), built with `QuerySchema` (`02-schemas.md` › Scenario 5);
the controller only wraps it in `createRequestSchema`. The domain imports
nothing from the API, so the use-case types the parsed query with the
query-dsl's own types over the entity's — `List`, `MoneyRange`, `DateRange`,
`Search`, `Sort`, `PagePagination` — and the controller passing
`request.query` is what `tsc` checks against it. The use-case maps each param
to its column — one line per field, a rename and nothing else — and passes
each value exactly as the parse produced it (`ARC-CTR-8`):

The aggregate's list query lives in `order.types.ts`, typed by query-dsl over
the entity, because both list operations take it and an operation never
imports another (`ARC-LAY-9`). The scope is required in the input: the
internal surface reads across tenants in its own use-case (`SCP-6`). The scope
goes to `where`, never to `filter`, and the object form throws on `undefined`,
so a missing scope can never widen the read (`ARC-SEC-1`).

```typescript
// order.types.ts
export type OrderListQuery = {
  amount?: MoneyRange
  created_at?: DateRange
  pagination: PagePagination
  search?: Search<'customer_email' | 'number'>
  sort: Sort<'amount' | 'created_at'>
  status?: List<OrderStatus>
  tz?: string
}
```

```typescript
// use-cases/order/list-orders/list-orders.types.ts
import type { Order, OrderListQuery } from '../../../order.types'

export type ListOrdersInput = {
  organization_id: Order['organization_id']
  query: OrderListQuery
}
```

```typescript
// use-cases/order/list-orders/list-orders.ts
import { Injectable } from '@nestjs/common'
import { InjectRepository, type Repository } from '@turystack/nestjs-database'

import type { ListOrdersInput } from './list-orders.types'

const COLUMN = {
  amount: 'total_cents',
  created_at: 'created_at',
  customer_email: 'email',
  number: 'number',
} as const

@Injectable()
export class ListOrdersUseCase {
  constructor(
    @InjectRepository('order') private readonly orderRepository: Repository<'order'>,
  ) {}

  async execute(input: ListOrdersInput) {
    const { query } = input

    return this.orderRepository.findPage({
      where: { organization_id: input.organization_id },
      filter: {
        status: query.status,
        total_cents: query.amount,
        created_at: query.created_at,
      },
      search: query.search && {
        ...query.search,
        fields: query.search.fields.map((field) => COLUMN[field]),
      },
      sort: query.sort.map((term) => ({ ...term, field: COLUMN[term.field] })),
      pagination: query.pagination,
      timeZone: query.tz,
    })
  }
}
```

`COLUMN` maps the API's names to the table's columns; the values are never
touched. A read across organizations — the internal surface — is a second use-case, not
the one above with its scope left out (`turystack-modeling-pattern` › `SCP-6`). Its name
carries the decision, so a review sees it; the organization becomes a filter the
operator may choose. This is not a variant `UC-10` folds into parameters: the
order table is scoped by its tenant, and leaving the tenant out is a second
decision, not a narrower read. The boundary's shape is `listOrdersQueryShape`
plus `organization_id: IdsSchema()`, in the route contract (`PRJ-6`,
`03-controllers.md` › Scenario 4); `COLUMN` is this operation's own map,
written as in `ListOrdersUseCase`; and no `where` means every tenant, by this
operation's name — never by an `undefined`:

```typescript
// use-cases/order/list-orders-across-organizations/list-orders-across-organizations.types.ts
import type { Ids } from '@turystack/query-dsl'

import type { OrderListQuery } from '../../../order.types'

export type ListOrdersAcrossOrganizationsInput = {
  query: OrderListQuery & { organization_id?: Ids }
}
```

```typescript
// use-cases/order/list-orders-across-organizations/list-orders-across-organizations.ts
@Injectable()
export class ListOrdersAcrossOrganizationsUseCase {
  constructor(
    @InjectRepository('order') private readonly orderRepository: Repository<'order'>,
  ) {}

  async execute({ query }: ListOrdersAcrossOrganizationsInput) {
    return this.orderRepository.findPage({
      filter: { organization_id: query.organization_id, status: query.status },
      sort: query.sort.map((term) => ({ ...term, field: COLUMN[term.field] })),
      pagination: query.pagination,
      timeZone: query.tz,
    })
  }
}
```

- The return is the `PaginatedResponse` of entities `findPage` built — a page
  of entities is what `UC-6` allows, and the controller hands it over as is.
- A filter the endpoint does not declare cannot reach `findPage`: the query
  schema refused it at the edge (`ARC-SEC-4`).
- `amount` arrives as a `MoneyRange` and `total_cents` receives that same
  value; reshaping it (`{ min, max }`, cents ↔ reais) is a second grammar.

### Naming

The verb says the intention; the layer says the suffix. One table for the
use-case, the orchestrator, the route's `operationId` (`03-controllers.md` ›
`CTL-15`) and the SDK hook generated from it (`turystack-frontend-pattern` ›
`API-10`):

| Intention | Use-case | Orchestrator | `operationId` · hook |
|---|---|---|---|
| create one | `CreateRoleUseCase` | `CreateRoleOrchestrator` | `createRole` · `useCreateRole` |
| read one; absent is an error | `GetRoleUseCase` — throws the catalogue's `*_not_found` | — (a read of one context is one use-case; only a read that spans contexts is a `Get…Orchestrator`) | `getRole` · `useGetRole` |
| read one; absent is an answer | `FindUserUseCase` — returns `undefined` | — | — (a route reads with `Get`) |
| list | `ListRolesUseCase` — `findPage`, paged | `ListRolesOrchestrator` | `listRoles` · `useListRoles` |
| read every row whose field holds one of the values | `ListPermissionsByKeysUseCase` — `findMany`, unpaged | — | — (a route lists with `List`) |
| change the editable fields | `UpdateRoleUseCase` | `UpdateRoleOrchestrator` | `updateRole` · `useUpdateRole` |
| change one attribute that has its own rule or permission | `ChangeMembershipRoleUseCase` | `ChangeMemberRoleOrchestrator` | `changeMemberRole` · `useChangeMemberRole` |
| delete one | `DeleteRoleUseCase` | `DeleteOrganizationOrchestrator` | `deleteRole` · `useDeleteRole` |
| move along the entity's lifecycle | a domain verb: `RevokeInvitationUseCase`, `ConsumeOtpUseCase` | the same verb | `revokeInvitation` · `useRevokeInvitation` |
| link or unlink two records of a relation | `AddPermissionToRoleUseCase`, `RemovePermissionFromRoleUseCase` | — | `addPermissionToRole` |
| an action the person names | never a use-case | `InviteMemberOrchestrator`, `SignUpOrchestrator`, `AcceptInvitationOrchestrator`, `RemoveMemberOrchestrator` | `inviteMember` · `useInviteMember` |

- **The entity is the table's name in PascalCase** (`Membership`, `Otp`), the
  resource of a route its noun on the wire (`member`). A variant of one
  operation is a parameter, never a second verb (`UC-10`); a bulk variant
  keeps the verb and names its scope (`RevokeWorkspaceInvitationsUseCase`).
- **Get or Find is a promise about absence.** `Get` throws the catalogue's
  not-found and its caller never checks; `Find` answers `undefined` and its
  caller decides. A `Get` that returns `null` or a `Find` that throws is the
  wrong name. `Find` reads **one**: a read of many by a field is
  `List<Entities>By<Field>` (`ListPermissionsByKeysUseCase`), never
  `FindPermissions`.
- **A read never writes.** `Get`, `Find` and `List` neither insert, update,
  delete nor publish — the caller trusts a read to be repeatable. A read that
  finds something still to write says so in its answer
  (`FindSocialUserUseCase` → `{ user, linkNeeded }`), and the orchestrator
  calls the write's own use-case (`CreateUserSocialIdentityUseCase`) in the same
  transaction.
- **Update or Change.** `Update` writes the fields the edit form holds, under
  the resource's `update` permission. An attribute with its own rule or its
  own permission — a member's role, a user's e-mail, a password — is
  `Change<Entity><Attribute>`, its own route and its own key (`CTL-14`).
- **The domain verbs of a lifecycle** are an allowlist, the same in this file
  and in `gate:operation-naming`: `Claim` · `Complete` · `Consume` · `Lock` ·
  `Renew` · `Reset` · `Revoke` · `Rotate` · `Verify`. `Reset` replaces a secret
  without the old one (`ResetUserPasswordUseCase`, after a code proved the
  person); `Change` asks for the old one (`ChangeUserPasswordUseCase`). A
  product whose lifecycle needs another (`Cancel`, `Pay`, `Void`, `HandOver`)
  declares it in **one place**: its root `package.json`, under
  `turystack.lifecycleVerbs` —
  `{ "turystack": { "lifecycleVerbs": ["Cancel", "HandOver", "PickUp"] } }`,
  each a verb of the product's docs, PascalCase (or `hand-over`, `handOver`).
  `gate:operation-naming` and `gate:route-operation-id` both read that list, so
  the use-case (`HandOverShipmentUseCase`), the route (`handOverShipment`) and
  the hook (`useHandOverShipment`) are held to one table; a multi-word verb is
  read whole (`HandOver` opens `HandOverShipment`; `Hand` alone does not). A
  synonym of a row of the table (`Add`, `Issue`, `Register`, `Found`, `Edit`,
  `Rename`, `Discard`, `Remove` for a record) never enters — the gate refuses
  it in the list. ✅ `"lifecycleVerbs": ["Take", "HandOver"]` → `takeTicket`,
  `HandOverShipmentUseCase` · ❌ `"Rename"` (a synonym of `Change`) ·
  ❌ `"hand_over"` (no verb grammar) · ❌ `TakeTicketUseCase` with no `Take`
  declared.
- **What the person names belongs to the composition — the orchestrator or the flow.** `SignUp`, `SignIn`,
  `InviteMember`, `AcceptInvitation`, `ResendInvitation`, `RemoveMember`,
  `ChooseOrganization`, `SwitchSession`, `ResetPassword`, `ConfirmEmailChange`,
  `RequestEmailChange`, `SendCode` — the words of the screen's button. The
  orchestrator verbs beyond the table are the gate's second allowlist: `Accept`
  · `Choose` · `Confirm` · `Invite` · `Remove` · `Request` · `Resend` · `Reset`
  · `Send` · `Sign` · `Switch`. A use-case never takes one: underneath
  `InviteMemberOrchestrator` the write is `CreateInvitationUseCase`.
- **The files follow the class.**
  `use-cases/role/create-role/create-role.use-case.ts` exports
  `CreateRoleUseCase`; `create-role.use-case.test.ts`, `create-role.types.ts`
  and `index.ts` sit beside it. An orchestrator is
  `orchestrators/role/create-role/create-role.orchestrator.ts` exporting
  `CreateRoleOrchestrator`; in `domains/~orchestration/src`,
  `flows/order/place-order/place-order.flow.ts` exports `PlaceOrderFlow` and
  `steps/order/charge-order/charge-order.step.ts` `ChargeOrderStep`. The
  injected field is the class's name in lower camel case, never shortened:
  `createRoleUseCase: CreateRoleUseCase`, `publisherService: PublisherService`,
  `notificationService: NotificationService`,
  `roleRepository: Repository<'role'>` — in a controller and an orchestrator as
  in a use-case (`PRJ-8`, `gate:full-names`).
- **A port the library defines keeps its method.** A use-case that implements
  a library's interface (`AccessProfileResolver.resolveProfile`) is still named
  by the table — `FindAccessProfileUseCase` — and keeps the method the
  interface asks for.

### Before writing a use-case

`ARC-LAY-10` is decided here, before the first line:

1. List what exists: the domain's `use-cases/{context}/` and `orchestrators/`,
   the flows and steps of `domains/~orchestration`, and the barrels of the
   domains the operation will read from.
2. Take from the request every read, write and rule that an existing use-case
   already owns. That part is **called**, not written again.
3. What is left is the new use-case — one responsibility, in one context, with
   a name that says it. If what is left is nothing, the operation is an
   orchestrator over existing use-cases. If what is left is the same read or
   write with a narrower filter, it is a parameter of the existing use-case
   (`UC-10`).
4. More than one use-case of the domain → an orchestrator composes them. Another
   domain involved → a flow does. Never widen an existing use-case with a flag that switches on
   a second responsibility, and never copy its query into the new one.

```text
request: "onboarding creates the person and their wallet"

exists    CreateUserUseCase          (identity)  inserts the user
exists    CreateWalletUseCase        (billing)   inserts the wallet
new       —                                       nothing left to write
result    OnboardUserFlow → CreateUserUseCase → CreateWalletUseCase
```

### Orchestrators

An orchestrator composes use-cases into one operation. It holds the order of
the steps, the transaction or the compensation across them, and the hand-off of
one step's result into the next step's input — and nothing else: no query, no
guard, no adapter, no publish of its own.

It is the normal place for any operation that reaches more than one context —
not an exception kept for rare cases. Once each use-case writes one context
(`UC-8`), every flow a person sees as one step and the database sees as
several tables is an orchestrator. The IAM domain's:

| Orchestrator | Composes |
|---|---|
| `user/sign-up`, `user/sign-in-with-provider` | `create-user`, `create-organization`, `create-workspace({ is_default })`, `create-membership({ role_key })` |
| `organization/create-organization` | `create-organization`, `create-workspace({ is_default })`, `create-membership({ role_key })` |
| `invitation/invite-member`, `invitation/accept-invitation` | the invitation and the membership; the seat limit is an input, read from billing by the flow that calls it |
| `user/reset-password`, `user/change-password` | the user's password, `revoke-sessions` |
| `user/verify-contact`, `session/sign-in-with-code` | the code's consumption, the user |
| `membership/change-member-role`, `membership/remove-member` | the membership, the role's reach, `revoke-sessions` |
| `workspace/delete-workspace` | the workspace, its memberships |
| `session/choose-organization`, `session/switch-session` | the memberships a person holds, the session's scope |
| `session/complete-sign-in` | the user, the session, the OAuth authorization in progress (`@turystack/nestjs-oauth`) |

- **Composes one domain.** Every use-case it injects is of its own package; one
  that needs another domain's is a flow (*Flows and steps*).
- **Lives** in the domain that owns the operation it delivers:
  `orchestrators/{context}/{operation}/{operation}.orchestrator.ts`, with its
  `.types.ts`, `.orchestrator.test.ts` and `index.ts`, exported by the domain
  barrel like a use-case (`UC-13`).
  The context is the aggregate the operation is about — the one its name
  starts from.
- **Injects** use-cases only, its own domain's (`ARC-LAY-9`). A step that must be compensated uses `new Saga(name)` inside
  `execute` (*Compensation with `@turystack/saga`*) — a class created per
  execution, not an injected dependency. Never `DatabaseService`, a repository, an adapter or a publisher (`ARC-LAY-9`).
- **Never** calls another orchestrator: one level, so a request's depth reads
  from one file.
- **Owns the transaction** when the composition is atomic: `@Transactional()` on
  the orchestrator; the use-cases inside join it, and their `onAfterCommit`
  callbacks run after the outer commit. Only when no composed use-case calls
  an external service (`ARC-CON-3`): the join is invisible from the
  orchestrator's file, so check every step. If one does, the composition is a
  saga (`new Saga(name)` of `@turystack/saga`, per execution), not a transaction.
- **Emits nothing of its own.** Each composed use-case publishes its own event
  (`EVT-3`); there is no composite event.
- **Returns** what `UC-6` allows: an entity, a collection or nothing.
- **Is called** by a controller or a handler exactly as a use-case is.

```typescript
import { Transactional } from '@turystack/nestjs-database'

import { CreateMembershipUseCase } from '@/use-cases/membership/create-membership/index.js'
import { CreateOrganizationUseCase } from '@/use-cases/organization/create-organization/index.js'

import type { CreateOrganizationInput } from './create-organization.types.js'

@Injectable()
export class CreateOrganizationOrchestrator {
  constructor(
    private readonly createOrganizationUseCase: CreateOrganizationUseCase,
    private readonly createMembershipUseCase: CreateMembershipUseCase,
  ) {}

  @Transactional()
  async execute(input: CreateOrganizationInput) {
    const organizationCreated = await this.createOrganizationUseCase.execute({ name: input.name })

    await this.createMembershipUseCase.execute({
      organization_id: organizationCreated.organization_id,
      role_key: 'owner',
      user_id: input.user_id,
    })

    return organization
  }
}
```

Both writes commit together or neither does (`ARC-CON-1`).

### Flows and steps

What crosses domains lives in one package, `domains/~orchestration`
(`@acme/orchestration`). It depends on the domains and no domain depends on it,
so two domains that need each other's facts never depend on each other.

```text
domains/~orchestration/src/
├── flows/
│   └── order/                        the context: what the action is about
│       ├── place-order/
│       │   ├── place-order.flow.ts        PlaceOrderFlow, the whole action
│       │   ├── place-order.types.ts
│       │   ├── place-order.flow.test.ts
│       │   └── index.ts
│       └── repeat-order/ …
├── steps/
│   └── order/
│       └── charge-order/
│           ├── charge-order.step.ts       ChargeOrderStep, what both flows do
│           └── …                          the same four files
├── support/
│   └── orchestration.providers.ts
└── index.ts                          exports the flows, never a step
```

- A **flow** is the whole action, called by a controller or a handler. It calls
  use-cases and orchestrators of any domain, and steps; never another flow.
- A **step** is the piece two flows share. It calls use-cases and orchestrators
  of any domain; never a step nor a flow. New code is always a flow: the step is
  born when a second flow would repeat the same lines (`UC-15`).
- Both have a use-case's shape: one `execute(input, options?)`, the reader and
  the lock in `options` (`UC-14`), `@Transactional()` when every write is the
  database's, `new Saga('<Operation>')` when a step calls a provider.
- Neither decides. A flow reads a fact from one domain and passes it in the
  input of the next; the rule over that fact is the use-case's entity. An `if`
  over a business state there is a rule in the wrong place (`UC-4`).
- A flow exists for an action, or for a verdict of another domain. A read that
  only shows another domain's data is a use-case with a join (`UC-9`).
- The package registers nothing of its own: an app imports each flow it
  delivers and the providers of the domains behind it (`ARC-TOP-3`).

```typescript
import { Transactional } from '@turystack/nestjs-database'

import { GetPlanLimitUseCase } from '@acme/billing'
import { type CreateOrderInput, CreateOrderUseCase } from '@acme/order'

@Injectable()
export class PlaceOrderFlow {
  constructor(
    private readonly getPlanLimitUseCase: GetPlanLimitUseCase,
    private readonly createOrderUseCase: CreateOrderUseCase,
  ) {}

  @Transactional()
  async execute(input: PlaceOrderInput, options: PlaceOrderOptions) {
    const orderLimit = await this.getPlanLimitUseCase.execute(
      { organization_id: input.organization_id, resource: 'order' },
      options,
    )

    return this.createOrderUseCase.execute({ ...input, order_limit: orderLimit }, options)
  }
}
```

`CreateOrderUseCase` counts the month's orders and refuses above `order_limit`:
the rule is the order's, the number is billing's, and only the flow knows both.
The next use-case never fetches the fact again: existence and ownership
(`UC-3`) were proven by the call that loaded it. The input derives from the
schemas (`SCH-3`), typed from the owner's: a domain may import another's schema
and types, never its operations.

A reaction that may happen later is not a flow: it is an event and a consumer
(`ARC-CON-13`, `09-events.md`).

Not every use-case needs an orchestrator. Loading its **own** aggregate —
`CancelOrderUseCase` reading the order it cancels — is the use-case's own work
and stays in it; that is not a copy (`ARC-LAY-10`). The orchestrator appears
when a step is another use-case's whole responsibility.

### Registration per consumer

The consumer registers the use-case and its transitive dependencies: the API in the
domain's file of `modules/domains/` (`PRJ-23`), a handler in its own module.
Do not create `OrderModule` just to re-export all of the domain's providers. A
small handler must not carry operations it never runs.

### ❌ Never do

- `[UC-1]` Create an `OrderService` with several business methods.
- `[UC-14]` Put `reader` or `lock` in an operation's input — `execute({ invoice_id, reader })`, `GetInvoiceInput = { invoice_id; lock?: 'update' }` — or read `input.reader` in the repository call; they are `options`: `execute({ invoice_id: invoice.invoice_id }, { reader })`.
- `[UC-14]` Build, widen or replace the reader inside an operation — `systemReader()` in a use-case a controller calls, or `readerFromContext` in a use-case; the entrypoint builds it and every operation passes it on.
- `[UC-14, REP-11]` Lock a parent row of another context in the orchestrator to serialize a count (`getStoreUseCase.execute({ store_id: input.store_id }, { lock: 'update', reader })` only to guard a product limit) — the use-case that counts takes `advisoryLock` on (rule, scope).
- `[UC-2]` Validate email, enum or required again inside `execute`.
- `[PRJ-6]` Give a use-case a `{operation}.schema.ts`: its input is an internal type.
- `[UC-4]` Implement a guard with an `if` over state instead of calling the entity.
- `[REP-10]` Inject another domain's repository, or write its table; its columns come in a read by `with`.
- `[PRJ-11]` Move a read or a write into `support/` as a function that receives the repository — it is a use-case of its context.
- `[ARC-CTR-8]` Reshape a filter value between the query and `findPage`, or put a scoped read's scope in `filter` (only the across-organizations operation filters by organization).
- `[SCP-6]` Make the scope optional so one use-case serves the client and the internal surface — `organization_id === undefined ? undefined : eq(…)` reads every tenant the day the controller forgets it.
- `[ARC-LAY-9]` Inject an operation into a use-case — of this domain or another.
- `[ARC-LAY-2]` Import a class or a token from `adapters/` — inject the port's `Symbol` from `ports/<name>/<name>.port.ts` (`@Inject(PAYMENT_PORT) private readonly paymentPort: PaymentPort`).
- `[ARC-LAY-9]` Give an orchestrator, a flow or a step a repository, an adapter, a guard or another of its own kind.
- `[ARC-LAY-4]` Inject `GetPlanLimitUseCase` of billing in a use-case or an orchestrator of order — the action is a flow, and the limit is an input.
- `[UC-15]` Write a step for one flow, or for a second one that may come.
- `[UC-16]` Keep a table, an entity, a rule, a topic or a helper in `domains/~orchestration`.
- `[UC-17]` Leave a use-case exported "for later": nothing calls it, and its tests keep it alive.
- `[UC-18]` `const order = await this.orderRepository.findById(input.order_id)` and then `if (!order) { throw … }` — or the same with a `findFirst` whose `where` is only the id, or a `findFirstOrThrow` by the id alone: `findByIdOrThrow(input.order_id, notFound)`.
- `[UC-19]` Delete and return `void`, `true` or the entity read before the delete — return `productDeleted`, what the repository answered.
- `[ARC-LAY-10]` Write a query, a write or a guard an existing use-case already owns.
- `[ARC-LAY-10]` Add a flag to an existing use-case so a second caller can reuse it with different behavior.
- `[UC-6]` Return an invented partial object or an ORM row.
- `[UC-13]` Name the same intention twice — `AddRole` beside `CreateWorkspace`, `IssueInvitation`, `RegisterUser`, `RenameWorkspace`, `DiscardOrganization` — or drop the suffix (`CreateRole`, `create-role.ts`); a `Get` that returns `undefined`, a `Find` that throws or reads many (`FindPermissions` for `ListPermissionsByKeys`); a `Find`/`Get`/`List` that inserts, updates, deletes or publishes (`FindSocialUser` linking the identity it found); a person's action (`InviteMember`, `SignUp`) as a use-case.
- `[UC-7]` Keep `private availableSlug()` inside `SignUp` while `SignInWithProvider` builds the slug another way — the retry is `Organization`'s, and `create-organization` is the one operation both orchestrators call.
- `[UC-8]` Inject `Repository<'organization'>`, `Repository<'workspace'>` and `Repository<'membership'>` into `CreateOrganizationWithFounderUseCase` — each is its context's create, and founding the tenant is an orchestrator.
- `[UC-8]` Keep a use-case in `use-cases/membership/` that injects `Repository<'user'>`.
- `[UC-9]` Read a page of memberships, then each member's user and role by id — or through a `related()` helper that injects three repositories; one `findPage` with `with` answers it.
- `[UC-9]` Query inside a loop to gather information — `for (const invoice of page.data) { await this.organizationRepository.findById(invoice.organization_id) }`, or the same in `Promise.all(page.data.map(…))`: 50 rows are 50 trips. The relation goes in the `with`.
- `[UC-9, ARC-LAY-4]` Write a flow that lists the invoices and then asks IAM for each organization's name — the invoice's read joins it.
- `[UC-9]` Update one by one, in a loop, a set that grows with the customer — `updateMany`, or an event per item.
- `[UC-10]` Write `ListOwnOrganizationsUseCase` beside `ListPlatformOrganizationsUseCase`, or `EndSession`, `RevokeSession` and `RevokeOtherSessions` — one operation, its variants as parameters.
- `[UC-10, SCP-6]` Type `list-memberships({ organization_id?: string; user_id?: string })` — both absent reads every row; the input is the union `{ organization_id } | { user_id }`.
- `[SCH-1]` Type an input `{ key: string; name: string; kind: 'environment' | 'organization' | 'platform' }` when `Role['key']`, `Role['name']` and the contract's enum exist.
- `[UC-11]` Persist, then check the origin state; or validate, persist and call the provider last; or end a state change without publishing its event.
- `[UC-11, EVT-4]` Send the e-mail, write the audit row or index the search from the use-case — each is a consumer of the event.
- `[UC-12]` Write `status: 'canceled'` and then call the provider, undoing the write when it refuses.
- `[UC-12]` Mark a provider's entity done on the request when the provider confirms by webhook — the request writes the pending state; the webhook writes the result.
- `[ARC-CON-1]` Write the database and call a provider in one operation without stating the strategy — provider first for a mirrored entity (`UC-12`), a saga or an event for any other effect.
- `[ARC-CON-3]` Keep `@Transactional()` open around an external call.
- `[UC-11, ARC-CON-5]` Write and publish in an `execute` with no `@Transactional()` because it calls a provider — move the two to a private transactional method; or decorate the write and publish after it returns.
- `[ARC-LAY-9]` Inject `Saga` in a constructor or register it as a provider — it is `new Saga('<Operation>')` inside `execute`, one per execution.
- `[UC-12]` Use a saga for an entity mirrored at a provider — the provider confirms first and the write follows, so there is nothing to compensate.
- `[ARC-DEL-5]` Call `saga.rollback()` and return — the failure is rethrown after the compensations run.
- `[ARC-OBS-4]` Catch an error only to `logger.error` + `throw`; the boundary already logs the failure.
- `[ARC-ERR-7]` Swallow an error or return `null` after a failure.
- `[ARC-RES-9]` Handle an outage of Postgres, Redis, SQS or any infrastructure of ours — a `catch` names a business refusal and rethrows the rest.

# Entities

**Concept.** Rich domain model: state **and** behavior (rules, transitions, invariants), not an anemic bag of data. The entity is the **owner of the business invariants** — it is what the use-case calls at **step 3 of the ladder** (the guards that throw 409). Guard before mutating; invalid state is unreachable. The entity **never** knows about infra (repository, adapter, ORM, HTTP).

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack · Drizzle · Zod. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-backend-pattern` › *How
> a section is written*.

---

**Rules defined here:** `ENT-1` · `ENT-2` · `ENT-3` · `ENT-5` · `ENT-7` ·
`ENT-8` · `ENT-9` · `ENT-10` · `ENT-11` · `ENT-12` · `ENT-L1` · `ENT-L2` · `ENT-L3` · `ENT-L4` — the law is the *Invariants* table
below; every ❌ item cites the id it violates.

**Retired ids:** `ENT-4` · `ENT-6` — retired, not renumbered. A review or
commit citing one points at a rule that no longer exists; the number is never
reused.

## 🌐 Generic pattern (portable — stack-independent)

**ENT-1 — the entity owns the invariants.** The entity is the **only** one responsible for deciding business rules: the use-case delegates via guards — it never decides the 409 inline. A `checkIfX()`/`checkIfCanX()` guard covers **one** invariant, reuses a reader and throws the typed exception of the category (typically conflict 409; may be 401/403 in auth). **[ENT-1]**

**ENT-2 — guards without IO.** A guard does no IO (no repo, no adapter, no external I/O): it decides using only its own state and the arguments it receives. A rule that needs the database lives in the use-case, not in the entity. **[ENT-2]**

**ENT-3 — mutation calls guard(s) before mutating.** Every method that transitions state (mutation) calls the relevant guard(s) **before** changing any field. Invalid state is unreachable — the rule enforces that structurally. **[ENT-3]**

**ARC-LAY-2 — the entity never knows infra.** The entity does not import or reference a repository, adapter, ORM, database or HTTP. Its scope is the pure domain model. **[ARC-LAY-2]**

**ENT-5 — field ordering.** Always in this order (skip groups that do not exist):

1. **PK** — identifier of the aggregate.
2. **FKs** — and, for each FK, the **hydrated join next to it** is the **Identity** of the related domain (`customer_id` → `customer: CustomerIdentity`), never the full entity.
3. **Important fields** — the core of the business.
4. **Less important fields** — secondary/optional.
5. **Booleans** — flags.
6. **Status** — state enums.
7. **Timestamps + Audit** — `created_at`/`updated_at`/`deleted_at`, then `created_by`/`updated_by`/`deleted_by`.

**[ENT-5]**

**ARC-CTR-3 — FK hydrated as Identity.** Every FK always comes with the hydrated join as the **Identity** of the related domain (key fields only), never the full entity, never a bare id on its own. **[ARC-CTR-3]**

**ENT-7 — every `if` with a `{}` block.** No `if` without braces, no ternary hiding a `throw`. One statement per line. Applies to guards, readers and mutations. **[ENT-7]**

**ENT-8 — readers derive state, with no side effects.** Readers (`isX()`, `hasX()`) compute and return derived state; they never mutate a field, never do IO. **[ENT-8]**

**ENT-9 — the entity publishes the verdict of each action, from the guard the action runs.** An action a business rule may block — the order already shipped, the plan at its minimum, 10 of 10 seats used — has one guard, `checkIfCan<Verb>()`, and that guard answers twice: the write calls it and throws, and the entity's `can` runs it and reports `{ allowed, reason }`, where `reason` is the catalogue code the guard throws. The item's read publishes it as `<entity>.can.<verb>`, and so does every record of a list response — a row's menu, a bulk bar, a card on a board decide each action from what the list already returned, before the click: one the record's state rules out leaves, one the plan's limit blocks stays inert with its sentence (`ARC-ERR-9`), with no read per row and no rule re-derived. Two guards — one for the screen, one for the write — are two implementations of the rule, and the copy diverges first. Each action route on an item states the decision: `can: 'guarded'` (the read carries `can.<verb>`) or `can: 'none'` (nothing but permission blocks it), never neither; an action on a collection (`orders:bulk-cancel`, `DELETE orders`) states none, since no single record's read could carry its verdict. `can` holds business rules only: a permission (`401`/`403`), a rate (`429`) or a bug is never a verdict. A guard that needs data the entity does not hold takes it as an argument; the use-case loads it and passes it to both calls (`ENT-2`) — in the same statement that reads the item or the page, through its context's repository with `with` (`UC-9`), never one query per row and never a second repository. **[ENT-9]**

**ENT-10 — the entity knows what changed since it was loaded; its edit methods only assign.** An edit method (`rename`, `edit`, `cancel`) calls its guards (`ENT-3`) and assigns the fields it changes — nothing else: it builds no list of changes, sets no `updated_at` or `updated_by`, records no event and does no IO. What changed is measured, never declared: the entity compares each field with the value the read loaded, so the use-case asks it whether anything changed and what — each field with its value before and after — and writes and announces only that (`REP-12`, `EVT-13`). An entity the persistence did not load — built in memory, rebuilt from a message — knows nothing of the row, and is never written back as an edit. **[ENT-10]**

**ENT-11 — the entity does not decide who sees its row.** Who may read a row — the organization's member, the person it belongs to, anyone once it is published — is a property of the table and of the reader, not a business rule of the entity. It is declared once as the table's `readers` and applied by the repository to every read (`05-repositories.md` › *Readers*, `REP-13`): a row the reader cannot see never reaches the use-case, so there is nothing left for the entity to refuse. An entity keeps business rules only — no `checkIfReadableBy(reader)`, and, on a table with readers, no ownership check after the read (`checkIfBelongsToOrganization`): the filtered read already answered it, with the 404 that does not confirm the id exists. A second check on the entity is a second, older answer to the same question, and the two drift. **[ENT-11]**

**ENT-12 — methods over data the entity lacks become a child entity.** When a group of an entity's methods works on data its row does not have — a count from another table — those methods leave for a child entity in the same `.entity.ts`, instead of inflating the parent. **[ENT-12]**

- **Named after the parent.** `CampaignEvaluatorUsage`, never `Usage`.
- **Born from outside data.** One more method over the parent's own fields stays on the parent; a single guard that needs one outside value takes it as an argument (`ENT-2`).
- **Never stored.** No table, no repository, no write. Once it must be stored it is an entity of its own, in its own folder (`PRJ-4`).
- **The use-case builds it, the child decides.** The use-case loads the data and calls the guard; it holds no `if` over the limit (`ENT-1`).
- **Always in the parent's file.** It never moves to a file of its own, whatever the size; its schema lives in the parent's `.schema.ts`.

### Invariants (the law the gates enforce)


| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| ENT-1 | Entity decides the rule; use-case delegates via guard; never a 409 inline in the use-case | constitutional | `manual` | Scenario 1 / ❌ |
| ENT-2 | Guard covers one invariant; no IO (no repo/adapter/external I/O) | constitutional | `grit:no-io-in-entity` | Scenario 1 / ❌ |
| ENT-3 | Mutation calls guard(s) before mutating a field | constitutional | `manual` | Scenario 1 / ❌ |
| ENT-5 | Ordering: PK → FK+Identity → important → less important → booleans → status → timestamps+audit | constitutional | `gate:model-field-order` | Scenario 2 / ❌ |
| ENT-7 | Every `if` with a `{}` block; no `if` without braces; no ternary hiding a throw | constitutional | `biome:useBlockStatements` | Scenario 1 / ❌ |
| ENT-8 | Readers derive state, with no side effects and no IO | constitutional | `grit:no-io-in-entity` | Scenario 1 |
| ENT-9 | An action a rule may block has one `checkIfCan<Verb>()` guard, run by the write and by the entity's `can` (`verdicts` of `@turystack/entity`); the item read and every item of the list read publish `can.<verb>` = `{ allowed, reason }`, `reason` the catalogue code the guard throws; every action route on an item declares `can: 'guarded' \| 'none'`, a collection's none; a guard refuses only by throwing a catalogue 4xx business refusal | constitutional | `gate:entity-can` | Scenario 3 / ❌ |
| ENT-10 | An edit method calls its guards and only assigns fields — no change list, no `updated_at`/`updated_by`, no event, no IO; what changed is measured against what was loaded (dirty fields, `changes` with `before`/`after`), every changed field reported; an entity the persistence did not load is never written back as an edit | constitutional | `manual` | Scenario 4 / ❌ |
| ENT-11 | An entity holds no visibility rule: no `checkIfReadableBy`; which rows a reader sees is the table's `readers`, applied by the repository (`REP-13`), and on a table with readers no ownership check follows the read — the entity keeps business rules only | constitutional | `gate:table-readers` · `manual` | ENT-11 / ❌ |
| ENT-12 | A group of methods over data the entity lacks is a child entity: in the parent's `.entity.ts` whatever its size, its schema in the parent's `.schema.ts`, named after the parent (`CampaignEvaluatorUsage`), with no table, no repository and no write; the use-case builds it and it decides; once stored it is an entity of its own (`PRJ-4`) | constitutional | `gate:child-entity` · `manual` | Scenario 5 / ❌ |
| ENT-L1 | Every entity class of the file, a child included, decorated with `@Entity()` | stack lint | `gate:entity-decorator` | Scenarios 1–2 |
| ENT-L2 | An entity, a child included, is `extends EntityOf(<entity>Schema)` (`@turystack/entity`): the fields, their types and the copy of the row come from the schema, so the class declares no field, no constructor and no `columnsOf` of its own; the relations a read loaded with `with` are set by the repository; a closed-set column arrives typed, since the column is `schema.text({ enum })` over the values the schema's `z.enum` reads (`TAB-4`); never a `Row = Omit<…> & { status: string }`, never a cast | stack lint | `manual` | Scenarios 1–2 / ❌ |
| ENT-L3 | A field is named and typed by the schema alone — never declared again in the class, never re-cased | stack lint | `manual` | Scenarios 1–2 / ❌ |
| ENT-L4 | Every entity is tracked — `EntityOf(schema)` extends `TrackedEntity` — and is registered with `@Entity('<domain>.<entity>')`; the tracking state is the library's, beside the instance — never an `original`/`snapshot` field on it; a unit test marks a mock that stands for a loaded row with `trackEntity(mock)`; a child entity (`ENT-12`) carries the tracking too and never uses it | stack lint | `manual` | Scenario 4 / ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows in this section is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-LAY-2` | Domain does not import infra. | the entity imports no repository, no Nest decorator, no transport |
| `ARC-CTR-3` | FK referenced by Identity. | a related record is held as its Identity, never as the whole foreign entity |


---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack · Drizzle · Zod)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates, named in the scenario's title.
>
> **The examples are written as the code is** (`PRJ-13`): no law id and no explaining comment inside a ✅ block — the prose around it explains. A ❌ block names the id it violates as its label.

**Mechanisms per rule (NestJS · @turystack):**

- **ENT-1** — `entity.checkIfX()` throws the typed exception from `@turystack/exceptions` (conflict category → 409; `unauthorized`/`forbidden` in auth) — see `04-use-cases` (UC-3), `10-error-handling`.
- **ENT-2** — a guard is a synchronous method, no `async`, no `@Inject`; it takes only primitives or types from its own domain.
- **ENT-3** — a mutation is a `void` method that calls `this.checkIfX()` on the first line, before any field assignment.
- **ARC-LAY-2** — no import of `@turystack/nestjs-database`, `DatabaseService`, `Repository`, `Adapter` or `HttpService` in the entity.
- **ENT-5** — class convention enforced in review (see `00-overview`). The semantic order is possible because `@turystack/backend-config` turns `useSortedKeys` off for `**/*.entity.ts` — in every other file Biome sorts alphabetically.
- **ARC-CTR-3** — Identity via `with` on the table's repository: `{ user: { columns: { user_id: true, name: true } } }`; the `XxxIdentity` type is inferred from the schema via `Pick` (see `05-repositories`, REP-5).
- **ENT-7** — Biome (via `@turystack/backend-config`) enforces mandatory braces; review checks for a `{}` block in every generated guard.
- **ENT-8** — a reader returns `boolean` (or a derived primitive); it never modifies `this`.
- **ENT-9** — `get can()` returns `verdicts({ cancel: () => this.checkIfCanCancel() })` from `@turystack/entity`: a guard that returns nothing is `{ allowed: true, reason: null }`; one that throws an exception built by `createExceptions` with a business status — `400`, `404`, `409`, `410`, `422`, any 4xx but those below — is `{ allowed: false, reason: <its code> }` (`createExceptions` refuses a prefix or a code that is not snake_case, so every code it builds is a catalogue code); anything else is rethrown — a `TypeError`, a bare `CONFLICT`, a 5xx because a bug is not a verdict, and a `401`/`403`/`405`/`407`/`429` because permission, routing and rate are not business rules and `can` holds business only. A guard that returns a value — `false` included, which would read as allowed — throws a programming error, and so does one returning a promise (`ENT-2`), whose rejection is handled first so nothing surfaces as unhandled. With outside data, `can` is a method — `can(context: OrderContext)` — and the use-case loads the context once and passes it to the guards and to the mutation. The contract's item response extends with `can: CanSchema(['cancel'])` of `@turystack/fields`, which refuses a closed verdict with no reason, and the list pages that same response — `PaginatedResponseSchema(orderResponse)` — so every row carries it; the use-case of the read returns `{ ...pick(order), can: order.can }`, and the list's maps the page's `data` the same way with `meta` untouched. A `can(context)` on a list takes its context from the page's own statement — the relation it needs, read with `with` and only the `columns` the guard reads — so each row carries its own slice of it (`UC-9`). The verb is keyed as a wire value: `:mark-paid` is `can.mark_paid`. `defineContract` refuses a `can: 'guarded'` route whose item `GET` (same audience, same version) does not carry `can.<verb>` by type: `can` required at the response's top level — on every branch of a union — and `can.<verb>` a required `{ allowed: boolean, reason: string | null }`. The same check holds for the collection's list `GET` (same audience, same version), read on each item of its `data`. `gate:entity-can` reads the same statically, `can` at the top level of the item and of each list item, with the verb as one of its keys; types stay the runtime's.
- **ENT-11** — `gate:table-readers` reads every `domains/*/src/entities/**/*.entity.ts` (tests aside) and refuses a `checkIfReadableBy` in code, declared or called. The use-case passes `reader: options.reader` to the read instead (`04-use-cases.md` › *Reader and options*). A table only one audience reaches declares no readers, and keeps its scope in the read's `where` or in its ownership guard after the read (`turystack-modeling-pattern` › `SCP-7`).
- **ENT-12** — `@Entity('campaign.campaign_evaluator_usage') export class CampaignEvaluatorUsage extends EntityOf(campaignEvaluatorUsageSchema)`. The name in `@Entity` identifies the class to superjson; it is no table. `gate:child-entity` reads each `entities/<parent>/`: a class of `<parent>.entity.ts` other than the folder's own opens with the parent's name, takes its schema from `<parent>.schema.ts`, is in no `database.tables.ts` and has no repository injected; an entity class in any other file of the folder is refused, a second `*.entity.ts` by `gate:domain-anatomy`. Its tests sit in the parent's `.entity.test.ts`. An action the child blocks publishes its verdict as any other (`ENT-9`): the child has its own `can`, and the read spreads it beside the parent's.
- **ENT-10** — an edit method is a `void` method that runs its guards and assigns: `rename(name: Role['name']): void { this.checkIfEditable(); this.name = name }`. The use-case then reads `isDirty()`, `dirtyFields()` and `changes()` — `{ name: { before: 'Financeiro', after: 'Tesouraria' } }`, only the fields whose value really differs: a `Date` by its instant, a list or a json object by content at every depth (a `push` in place counts), `null` the same as `undefined`. Assigning a field the value it already holds changes nothing.
- **ENT-L4** — `@Entity('iam.role') export class Role extends EntityOf(roleSchema)`, which extends `TrackedEntity`. The repository snapshots every entity a read or a write hands out, in a `WeakMap` beside the instance: a spread, `JSON`, a zod parse or superjson carries none of it, so an event payload never holds tracking state. An entity built with `new` or rebuilt by superjson (an event's payload, a cache hit) is untracked: `isDirty()`, `dirtyFields()`, `changes()` and the repository's `update` throw `UntrackedEntityError` — load it again before editing it. A child entity (`ENT-12`) is always built with `new`: it is untracked, and nothing asks it what changed. In a unit test, the mock a mocked read returns stands for a loaded row: `trackEntity(mockRole())`.
- **ENT-L1** — `@Entity()` decorator from `@turystack/entity` (registers the class with superjson — the entity survives event/payload serialization). `gate:entity-decorator` asks it of each entity class of the file.
- **Schemas** — the entity imports its closed sets from the aggregate's `order.schema.ts`, and its `Order` type from `order.types.ts`, which infers it from that schema (`PRJ-6`). The aggregate holds five files: schema, types, entity, mock, barrel (`PRJ-4`); a child entity adds none (`ENT-12`).
- **ENT-L2** — `EntityOf(orderSchema)` answers a base class whose constructor takes the row as the schema's own type (`z.infer<typeof orderSchema>`) and copies only the keys of `schema.shape`, because the table's repository hydrates every read with `new Entity(row)`. A closed set is `text` in the database (`turystack-modeling-pattern` › `TAB-4`), declared `schema.text({ enum: ORDER_STATUSES })` over the list in `packages/database/src/schema/{domain}.enums.ts`, and the schema's enum is `z.enum(ORDER_STATUSES)` — so the column arrives typed as the union. The row a read returns may carry more than the columns — the relations it asked for with `with`, already hydrated into their own entities — and the repository sets those on the entity after the constructor runs, refusing a relation whose name is already a member of it (`nestjs-database`, `carryRelations`): copying the whole row would make every relation such a member, and the read would throw. A column declared again in the class would start `undefined` after the base filled it, so TypeScript refuses it. The mock builds the same type.
- **ENT-L3** — `order.created_at` is typed by the schema's key of that name, verbatim (`SCH-3`): if the schema changes, the field changes with it, and nobody copies it. A type elsewhere reads it by indexed access, `Order['created_at']`.
- **PKs** — the entity **never** generates an id, and neither does the use-case: the key is the table's prefixed id (`schema.id('<prefix>')`, `turystack-modeling-pattern` › `TAB-20`), generated by `@turystack/nestjs-database` in the table repository's `insert` (and `insertMany`, `upsert`) when the data carries none — `insert({ organization_id: input.organization_id, name: input.name })` answers the entity with its `<prefix>_…` key already set. No `randomUUID()`, `uuidv7()` or `generateId()` in a write; `generateId('<prefix>')` of `@turystack/fields/id` is for mocks and fixtures only (see `05-repositories`).
- **Registration** — the entity becomes what every read and write of its table returns by registering it in the domain's `src/database.tables.ts` (below).

### ✅ How to do it

**Scenario 1 — full anatomy: static, readers, guards, mutations:** `[ENT-1, ENT-2, ENT-3, ENT-7, ENT-8, ENT-L1, ENT-L2, ENT-L3, ENT-L4]`
```typescript
@Entity()
export class InvoiceEntity extends EntityOf(invoiceSchema) {
  isOpen(): boolean {
    return this.status === 'open'
  }

  hasBalance(): boolean {
    return this.total_in_cents > 0
  }

  checkIfCanPay(): void {
    const open = this.isOpen()

    if (!open) {
      throw new invoiceExceptions.alreadyPaid()
    }
  }

  checkIfHasBalance(): void {
    const withBalance = this.hasBalance()

    if (!withBalance) {
      throw new invoiceExceptions.emptyBalance()
    }
  }

  markAsPaid(): void {
    this.checkIfCanPay()
    this.checkIfHasBalance()
    this.status = 'paid'
  }
}
```

`EntityOf(invoiceSchema)` brings the fields, typed, and the change tracking
(`ENT-L2`, `ENT-L4`), so the class is only its rules: the readers, which derive state with no side effects
(`ENT-8`); the guards, one invariant each, every `if` with its braces (`ENT-1`,
`ENT-2`, `ENT-7`); and the mutation, which calls its guards before it changes a
field (`ENT-3`).

**Scenario 2 — the order of the fields is the schema's, FKs with their Identity beside them:** `[ENT-5, ARC-CTR-3, ENT-L1, ENT-L2, ENT-L3, ENT-L4]`
```typescript
// order.schema.ts
export const orderSchema = z.object({
  order_id: idSchema('ord').meta({ … }),

  customer_id: idSchema('cus').meta({ … }),
  customer: customerIdentitySchema.meta({ … }),

  total_in_cents: z.number().int().meta({ … }),

  note: z.string().nullable().meta({ … }),

  is_gift: z.boolean().meta({ … }),

  status: z.enum(ORDER_STATUSES).meta({ … }),

  created_at: z.date().meta({ … }),
  updated_at: z.date().meta({ … }),
  created_by: idSchema('usr').nullable().meta({ … }),
})

// order.entity.ts
@Entity('sales.order')
export class OrderEntity extends EntityOf(orderSchema) {}
```

The groups run in `ENT-5`'s order: the PK; each FK with its join beside it —
`customer` is a `CustomerIdentity`, the slim Identity of the related domain
(`ARC-CTR-3`); the important fields; the less important; the booleans; the
status; the timestamps and the audit. The class repeats none of them.

**Scenario 3 — one guard, two answers: the write's refusal and the read's verdict:** `[ENT-9, ENT-1, ENT-2, ENT-3, ARC-ERR-9]`
```typescript
import { Entity, EntityOf, verdicts } from '@turystack/entity'

@Entity('sales.order')
export class OrderEntity extends EntityOf(orderSchema) {
  isShipped(): boolean {
    return this.status === 'shipped'
  }

  checkIfCanCancel(): void {
    const shipped = this.isShipped()

    if (shipped) {
      throw new salesExceptions.orderAlreadyShipped()
    }
  }

  checkIfCanDelete(context: { has_payments: boolean }): void {
    if (context.has_payments) {
      throw new salesExceptions.orderHasPayments()
    }
  }

  can(context: { has_payments: boolean }) {
    return verdicts({
      cancel: () => this.checkIfCanCancel(),
      delete: () => this.checkIfCanDelete(context),
    })
  }

  cancel(): void {
    this.checkIfCanCancel()
    this.status = 'cancelled'
  }
}
```

The fields and the constructor are Scenario 1's. `checkIfCanCancel` is the one
guard of the action (`ENT-1`): the write throws it, `can` reports it. Outside
data comes in as an argument, loaded by the use-case (`ENT-2`). The read
returns the verdict beside the fields, the outside data reached through the
order's own relation in the same statement (`UC-9`):

```typescript
// use-cases/order/get-order/get-order.ts
const order = await this.orderRepository.findByIdOrThrow(
  input.order_id,
  () => new salesExceptions.orderNotFound({ resource_id: input.order_id }),
  { with: { payments: { columns: { payment_id: true }, limit: 1 } } },
)

const hasPayments = order.payments.length > 0

return { order_id: order.order_id, status: order.status, can: order.can({ has_payments: hasPayments }) }
```

The answer is `{ …, can: { cancel: { allowed: false, reason:
'sales.order_already_shipped' }, delete: { allowed: true, reason: null } } }`.
The list does the same for every row of the page, in the page's one
statement, with `meta` untouched:

```typescript
// use-cases/order/list-orders/list-orders.ts
const page = await this.orderRepository.findPage({
  where: { organization_id: input.organization_id },
  with: { payments: { columns: { payment_id: true }, limit: 1 } },
  pagination: query.pagination,
})

return {
  ...page,
  data: page.data.map((order) => ({
    order_id: order.order_id,
    status: order.status,
    can: order.can({ has_payments: order.payments.length > 0 }),
  })),
}
```

**Scenario 4 — an edit that only assigns, measured against what was loaded:** `[ENT-10, ENT-3, ENT-L4, ENT-7]`
```typescript
import { Entity, EntityOf } from '@turystack/entity'

@Entity('iam.user')
export class User extends EntityOf(userSchema) {
  rename(name: User['name']): void {
    this.checkIfActive()
    this.name = name
  }

  changePassword(passwordHash: User['password_hash']): void {
    this.checkIfActive()
    this.password_hash = passwordHash
  }
}
```

`rename` runs its guard and assigns; it never compares, never records what it
did and never touches `updated_at` (`ENT-10`). The use-case asks afterwards,
and the entity's test reads the same answers — the mock marked as loaded
(`ENT-L4`):

```typescript
const user = trackEntity(mockUser({ name: 'Bia', password_hash: 'argon2id$…old' }))

user.rename('Beatriz')
user.changePassword('argon2id$…')

expect(user.isDirty()).toBe(true)
expect(user.dirtyFields()).toEqual(['name', 'password_hash'])
expect(user.changes()).toEqual({
  name: { before: 'Bia', after: 'Beatriz' },
  password_hash: { before: 'argon2id$…old', after: 'argon2id$…' },
})
```

`changes()` reports every field that changed, each with its loaded and its
current value. A user renamed to the name it already has is not dirty, and the
use-case stops
there (`04-use-cases.md` › *Updating an entity*). The write and the event are
`05-repositories.md` › *Writing an entity back* and `09-events.md` (`EVT-13`).

**Scenario 5 — a child entity for the data the parent lacks:** `[ENT-12, ENT-1, ENT-2, ENT-L1, ENT-L2, PRJ-4]`
```typescript
// campaign-evaluator.schema.ts, after campaignEvaluatorSchema
export const campaignEvaluatorUsageSchema = campaignEvaluatorSchema
  .pick({ campaign_evaluator_id: true, evaluation_limit: true })
  .extend({ evaluation_count: z.number().int().meta({ … }) })

// campaign-evaluator.entity.ts
@Entity('campaign.campaign_evaluator')
export class CampaignEvaluator extends EntityOf(campaignEvaluatorSchema) {}

@Entity('campaign.campaign_evaluator_usage')
export class CampaignEvaluatorUsage extends EntityOf(campaignEvaluatorUsageSchema) {
  remaining(): number {
    return Math.max(this.evaluation_limit - this.evaluation_count, 0)
  }

  checkIfCanEvaluate(): void {
    const remaining = this.remaining()

    if (remaining === 0) {
      throw new campaignExceptions.evaluationLimitReached()
    }
  }
}
```

The limit is the evaluator's; the count is of another table, so what compares
the two is the child. The use-case loads both, builds it and calls the guard. Two
runs at once would read the same count, so the evaluator was read with `lock:
'update'` in the same transaction (`REP-11`):

```typescript
// use-cases/campaign-evaluator/run-campaign-evaluator/run-campaign-evaluator.use-case.ts
const evaluationCount = await this.campaignEvaluationRepository.count({
  where: (fields, { eq }) => eq(fields.campaign_evaluator_id, campaignEvaluator.campaign_evaluator_id),
})

const campaignEvaluatorUsage = new CampaignEvaluatorUsage({
  campaign_evaluator_id: campaignEvaluator.campaign_evaluator_id,
  evaluation_count: evaluationCount,
  evaluation_limit: campaignEvaluator.evaluation_limit,
})

campaignEvaluatorUsage.checkIfCanEvaluate()
```

### Registration

The table's repository hydrates with the entity it was given, and nothing else
does: there is no mapper and no repository class to hold one (`REP-5`).

```typescript
// domains/order/src/database.tables.ts
import { defineDatabaseTables } from '@turystack/nestjs-database'

import { databaseSchema } from '@acme/database'

import { OrderEntity } from './order.entity'

export const orderTables = defineDatabaseTables(databaseSchema, {
  order: { entity: OrderEntity, softDelete: 'deleted_at' },
})
```

- Every whole row read or written comes back as `new OrderEntity(row)` — the
  constructor `EntityOf(orderSchema)` gives it is the mapping (`ENT-L2`).
- Every entity a read or a write hands out is tracked: the repository takes
  its fields as the loaded state, beside the instance, so the use-case can ask
  it what changed and `update(entity)` can write only that (`ENT-10`,
  `05-repositories.md` › *Writing an entity back*).
- A relation loaded with `with` is hydrated by **its own** table's
  registration, at any depth, and set on the parent entity by the repository
  after its constructor ran, so an `OrderItemEntity` arrives inside the order
  without the order knowing how — and the order's constructor must not have
  copied a key of that name (`ENT-L2`).
- `columns` on a relation returns a plain object typed by what it picked, and
  `columns`/`returning` on the root return the partial row — never an entity,
  since a partial entity would carry guards over fields it does not have.
- The registration imports the entity; the entity never imports the
  registration, the library or the database package (`ARC-LAY-2`). The contract
  is not infrastructure: it is the one package an entity may import. The augmentation
  and the app-root wiring are in `05-repositories.md` › *Registering a table*.

### ❌ Never do

```typescript
// ❌ [ENT-7] if without braces — ALWAYS use a {} block
checkIfCanPay(): void {
  const open = this.isOpen()
  if (!open) throw new invoiceExceptions.alreadyPaid()
}

// ❌ [ENT-2] guard doing IO (a rule that needs the database lives in the use-case, not in the entity)
async checkIfNumberIsUnique() {
  if (await this.invoiceRepository.exists({ where: (fields, { eq }) => eq(fields.number, this.number) })) {
    throw new invoiceExceptions.numberAlreadyExists()
  }
}

// ❌ [ARC-LAY-2] entity importing infra
import { DatabaseService } from '@turystack/nestjs-database'

// ❌ [ENT-L2, ENT-L3] declaring the schema's fields again, or a constructor that copies the row
export class InvoiceEntity extends TrackedEntity {
  status!: Invoice['status']
  constructor(row: Invoice) { super(); Object.assign(this, columnsOf(invoiceSchema, row)) }
}

// ❌ [ENT-L2] a row type rebuilt to widen a closed set back to text — the column is
// schema.text({ enum: INVOICE_STATUSES }), so the row already is `Invoice`
type InvoiceRow = Omit<Invoice, 'status'> & { status: string }

// ❌ [PRJ-12] a constant of the domain on the entity — it goes to invoice.constants.ts
static MAX_OPEN_PER_USER = 5

// ❌ [ENT-9] a second rule for the screen — it drifts from the guard the write runs
get canCancel(): boolean { return this.status !== 'shipped' && this.status !== 'cancelled' }

// ❌ [ENT-9] a list whose rows carry no can — the row's menu fetches each item, or guesses
export const listOrdersSchemaResponse = PaginatedResponseSchema(orderSchema.pick({ order_id: true, status: true }))

// ❌ [ENT-9, UC-9] the context loaded once per row — a page of 50 is 50 queries, through a second repository
data: await Promise.all(page.data.map(async (order) => ({ …, can: order.can({ has_payments: await this.paymentRepository.exists(…) }) })))

// ❌ [ENT-9, ARC-ERR-5] a reason written by hand instead of the code the guard throws
can: { cancel: { allowed: false, reason: 'Pedido já enviado' } }

// ❌ [ENT-9] swallowing a bug as a verdict — verdicts rethrows anything not in the catalogue
try { this.checkIfCanCancel() } catch { return { allowed: false, reason: 'unknown' } }

// ❌ [ENT-11] the entity deciding who sees the row — the table's readers already filtered the read
checkIfReadableBy(reader: Reader): void {
  if (reader.kind === 'team' && reader.organization_id !== this.seller_organization_id) {
    throw new billingExceptions.invoiceNotFound({ resource_id: this.invoice_id })
  }
}
// ✅ findByIdOrThrow(input.invoice_id, notFound, { reader: options.reader })

// ❌ [ENT-12] a child named without its parent
@Entity('campaign.usage')
export class Usage extends EntityOf(usageSchema) {}

// ❌ [ENT-12] the parent inflated with methods over a count it does not have
export class CampaignEvaluator extends EntityOf(campaignEvaluatorSchema) {
  remaining(evaluationCount: number): number { … }
  isNearLimit(evaluationCount: number): boolean { … }
  checkIfCanEvaluate(evaluationCount: number): void { … }
}

// ❌ [ENT-12] a child over the parent's own fields — isOpen() belongs to CampaignEvaluator
export class CampaignEvaluatorState extends EntityOf(campaignEvaluatorSchema.pick({ status: true })) {}

// ❌ [ENT-12, ENT-1] the use-case deciding the limit
if (evaluationCount >= campaignEvaluator.evaluation_limit) {
  throw new campaignExceptions.evaluationLimitReached()
}

// ❌ [ENT-12, PRJ-4] a child in a file of its own, or a child with a table
entities/campaign-evaluator/campaign-evaluator-usage.entity.ts
campaign_evaluator_usage: { entity: CampaignEvaluatorUsage } // stored → entities/campaign-evaluator-usage/

// ❌ [ENT-3] mutating without a guard
markAsPaid() { this.status = 'paid' }

// ❌ [ENT-10] an edit method that keeps its own change list, stamps the version or publishes
rename(name: string) {
  this.changes = { name: { before: this.name, after: name } }
  this.name = name
  this.updated_at = new Date()
}

// ❌ [ENT-10, ENT-L4] an entity built in memory, edited and written back — it knows nothing of the row
const role = new RoleEntity({ ...input, role_id: input.role_id })
role.rename(input.name)
await this.roleRepository.update(role) // UntrackedEntityError — load it with the repository first

// ❌ [ENT-L4] tracking kept on the instance — it rides every spread, every payload, every log line
export class RoleEntity {
  #original = { ...this }
}

// ❌ [ENT-5, ARC-CTR-3] fields out of order (timestamp/status in the middle, FK far from its join)
order_id!: Order['order_id']
created_at!: Order['created_at']
customer_id!: Order['customer_id']
status!: Order['status']
customer!: Order['customer']
```

# Repositories & Persistence Policy

**Concept.** The repository of a table comes from the database library, and the
use-case injects it with the table in the token and the type's full name in the
field — `@InjectRepository('order') private readonly orderRepository:
Repository<'order'>` (`PRJ-8`). There is no domain repository layer:
hydration, soft delete, pagination and not-found — what used to justify one —
are the library's, so a class around it adds a file, a mock and no decision.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack · Drizzle. The split, `XXX-n` versus `XXX-Ln`, and why an `ARC-…`
> law is cited and never restated: `turystack-backend-pattern` › *How a
> section is written*.

---

**Rules defined here:** `REP-1` · `REP-2` · `REP-3` · `REP-4` · `REP-5` ·
`REP-8` · `REP-9` · `REP-10` · `REP-11` · `REP-12` · `REP-13` · `REP-L1` · `REP-L2` · `REP-L3` · `REP-L5` · `REP-L6` — the law is the *Invariants* table
below; every ❌ item cites the id it violates.

**Retired ids:** `REP-6` · `REP-7` — retired, not renumbered. A review or
commit citing one points at a rule that no longer exists; the number is never
reused.

## 🌐 Generic pattern (portable — stack-independent)

### Where persistence lives

An operation names, in its constructor, the repository of its context — the
one table its folder is named after (`UC-8`). That repository is the
persistence library's, typed from the schema and the table's registration —
never written by hand, never wrapped. It reaches the context's relations in
the same statement, another domain's included, so a read needs no second
repository (`UC-9`, `REP-10`).
What a table needs beyond rows — its entity, its soft delete — is declared
once, where the domain registers the table, and every read and write honours
it from there.

Who may see a row is the table's too. A table more than one audience reads
declares, once, which rows each kind of reader sees — the organization's, the
person's, the published ones, all of them — and every read and every write by
a predicate carries the reader of the operation, so the library filters it
(`REP-13`). No operation writes that filter again, and no entity checks it
after the read (`ENT-11`).

A list is the same: the library takes the filter, the sort and the page in the
one grammar the endpoint parsed (`ARC-CTR-8`) and returns the page in the shape
the response publishes.

### Writing an edit back

An edit is read, changed by the entity, and written back by the persistence
library — never rebuilt as a list of columns by the use-case (`REP-12`). The
library writes only the fields the entity changed since it was loaded, and
nothing at all when none did: no statement, no new version, no event to
announce. The write is optimistic: it holds only if the row still has the
version the entity was loaded with, so an edit made on a stale read is refused
(409) instead of silently overwriting what another writer changed — and the
`before` of every change is what the row really held. The row's version
(`updated_at`) belongs to the library: it stamps it on every write, strictly
increasing per row, and no caller writes it — which is what lets the version
name one write (`EVT-7`).

### Invariants (the law the gates enforce)

| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| REP-1 | Persistence speaks data verbs — the library's method table; no domain class wraps a table's repository, so no business verb reaches it | constitutional | `gate:no-business-verb-in-repository` | Method table / ❌ |
| REP-2 | The business rule stays in the use-case/entity; a query applies persistence policy only | constitutional | `manual` | Method table / ❌ |
| REP-3 | A soft-deleted table is registered as one: every read filters, removal is a soft delete, physical removal only through an explicit purge | constitutional | `gate:soft-delete-filter` | Soft delete / ❌ |
| REP-4 | A multi-table aggregate is read through its root's relations and written by one operation, in a transaction local to the aggregate | constitutional | `manual` | Injecting a table |
| REP-5 | Hydration is explicit and consistent: the entity's constructor is the mapping, a related FK is held as an Identity | constitutional | `manual` | Registering a table / ❌ |
| REP-8 | A recurring query needs a coherent index and a database case; an index is never added on intuition | constitutional | `manual` | Database placement |
| REP-9 | A schema change ships as a versioned migration compatible with the rollout | constitutional | `gate:migration-shape` | Database placement / ❌ |
| REP-10 | A use-case injects only its own domain's repositories and writes only its own domain's tables. A read reaches another domain's rows by a join — a relation in `with` to show them, `related` to filter by them, `relatedSort` to order by one — and that is preferred to a second read (`UC-9`). What needs the other domain's write, rule or operation is a flow of `domains/~orchestration`, which passes the fact in the input (`ARC-LAY-4`) | constitutional | `gate:database-service-scope` · `manual` | Injecting a table / ❌ |
| REP-11 | A check that reads rows another caller may change at the same time ("another owner remains", "the balance covers it") serializes on those rows: it reads them with the repository's row lock inside the operation's transaction before it decides; never a dummy write — a write whose data is only `updated_at` — standing in for the lock | constitutional | `gate:no-dummy-write-lock` | Row lock / ❌ |
| REP-12 | An entity edit is written back through the entity — only the fields it changed since it was loaded, conditioned on the version it was loaded with (a stale write is refused, 409); nothing changed, nothing written and no version bump. The row's version (`updated_at`) is the persistence library's: stamped on every write, strictly increasing per row, never written by a caller nor by a trigger the project adds | constitutional | `manual` | Writing an entity back / ❌ |
| REP-13 | A table reached by controllers of more than one audience declares its `readers` once, beside the schema (`defineReaders`), and registers them in `defineDatabaseTables(…, { <table>: { entity, readers } })`; every read and every write on it — by `where`, by key, an upsert — passes `reader: options.reader`, so what the reader cannot see never comes back, is never locked and never written; an insert writes the scope from the session, `query`/`raw` take `{ unscoped: true }` only where the call means every row, and a `with` the table's readers refuse is read in its own use-case | constitutional | `gate:table-readers` · `manual` | Readers / ❌ |
| REP-L1 | Every list is `findPage`, its slice counts `countBy`, and any other number of the rows `count` or `aggregate`, over `@turystack/query-dsl` values; the database pages, counts and sums, never a `.slice`, a `.length` or a `reduce` over rows read whole; never a string `where`, a coerced `page`/`limit`, a hand-written sort or a hand-written `GROUP BY`; every collection a route answers is that page, `{ data, meta }` of `PaginatedResponseSchema` — never a bare array nor a `data` without its pagination `meta`, on any method — and only a small join of ONE item stays embedded in the item (`invoice.lines`) | stack lint | `grit:no-hand-rolled-filter` · `grit:no-hand-rolled-list-query` · `gate:list-paginated` · `gate:no-memory-page` · `gate:no-rows-to-count` | Lists / ❌ |
| REP-L3 | A `with` block several reads share is a `<ENTITY>_RELATIONS` constant in its entity's `*.constants.ts`, declared `as const satisfies RepositoryWith<'<table>'>` (`@turystack/nestjs-database`): a relation or column the schema does not have fails where the constant is written | stack lint | `gate:relations-typed` | Relations constants / ❌ |
| REP-L2 | An optional value passes straight through: the repository skips a write key whose value is `undefined` (an update keeps the column, an insert takes the default; `null` clears), so no use-case, controller or test helper builds data or an input key by key around `undefined` — no `...(x === undefined ? {} : { x })` and no `...(x !== undefined ? { x } : {})` | stack lint | `gate:no-undefined-spread` | Undefined is skipped / ❌ |
| REP-L5 | A loaded entity is written back with `repository.update(entity)` — never `updateById(id, { field: entity.field })` for an edit; `touch: true` only when the aggregate changed through another table; `changes()` taken before the call; no `updated_at` in any write's data or `set` (the repository refuses it) and no `updated_at` trigger in a migration; `DatabaseStaleRecordError` (409, `database.stale_record`) answered, never caught to retry blind | stack lint | `manual` | Writing an entity back / ❌ |
| REP-L6 | A filter is said with the operators of the `where`: a row of another table with `related.<relation>.some`/`.none`, a condition nothing meets with `never()`, minutes added to a column with `addMinutes`, a free-text search with `matchesTerm`/`searchCondition`. `sql` is for what they cannot say — an aggregation, `lateral`, `distinct on`, a lock, a subquery correlated by a computed value — and there every table and column comes typed from the schema, never its name written as text | stack lint | `gate:no-raw-sql-filter` | Filtering by a related table / ❌ |
| REP-L4 | An i18n field (turystack-modeling-pattern) is written as the text the user typed and read as a plain string: the repository stores the reference, requests its translation after the commit (`i18n.translation_requested`) and projects every read into the request's locale. No use-case writes a locale, a translation, `<field>_source_locale` or `i18n_revision`; an edit form reads through `readReference`; a response's per-field meta comes from `contentLocales(entity)`; sort, filter and search name the field, never `<field>_<locale>` | stack lint | `manual` | i18n fields / ❌ |

Ids are stable across versions; a gap is a law that moved to the constitution.
`REP-7` became `REP-L1` — it names a library, so it is a stack lint, not a
portable law. The gate of `REP-10` refuses `DatabaseService` in an
operation, whose raw queries reach every table; an `@InjectRepository` naming
another domain's table is `UC-8`'s gate, and a write that reaches one through
`raw` stays with review.

**Why REP-1 forbids `cancelOrder` in persistence.** A business verb in the
persistence layer puts the same rule in two places: the entity that owns the
transition and the query that performs it. The next change touches one and
forgets the other, and the two disagree with no test failing. A wrapper class is
where that verb grows, so the wrapper is what the law removes.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-CON-1` | Every write declares its consistency strategy. | `@Transactional()` on the operation that owns the boundary |
| `ARC-CON-2` | A transaction is the size of the atomicity required. | the use-case that writes the aggregate; the orchestrator only when separate use-cases must commit together |
| `ARC-CON-4` | A transaction is not a concurrency tool. | a constraint, `lock: 'update'` on the rows the rule reads, or a transaction advisory lock when there is no row to lock (*Row lock*, *Advisory lock*) |
| `ARC-CON-12` | Shared state is answered first where the data lives. | a row lock or an advisory lock answers a race on Postgres data; `@turystack/nestjs-lock` only for what is outside the database; a slow read by its index, then a table a routine refreshes, then `CacheService` (*A slow read*). Each library keeps a DynamoDB table of its own |
| `ARC-CTR-6` | A contract-breaking change ships compatible with the rollout. | expand → backfill → contract, in separate migrations |
| `ARC-CTR-8` | One list grammar at every edge; only param → column is translated. | `findPage` takes the query-dsl values; the use-case maps names, never values |
| `ARC-LAY-8` | Infra covered by a lib is used directly, never wrapped. | `Repository<'order'>` injected; no `order.repository.ts`, no `infrastructure/database` |
| `ARC-SEC-1` | Scope comes from the authenticated context. | on a table with readers, `reader` built from the session (`readerFromContext`) and passed in `options`; otherwise `where: { organization_id: profile.organization_id }` — never a filter from the query |

---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack · Drizzle)

### The method table

Every method below is a data verb (`REP-1`). Signatures, options and the
DynamoDB counterpart belong to the `@turystack/nestjs-database` documentation.

| Method | In | Out |
|---|---|---|
| `findByIdOrThrow(id, error, options)` | PK of a record that must exist (`UC-18`); the domain's typed error (or a factory); `with`, `columns`, `lock` | `Entity` |
| `findById(id, options)` | PK, when absence is an answer | `Entity \| undefined` |
| `findFirst(config)` / `findFirstOrThrow(config, error)` | `where`, `with`, `orderBy` | `Entity \| undefined` / `Entity` |
| `findMany(config)` / `findManyByIds(ids)` | `where`, `with`, `orderBy`, `limit`, `offset` / PKs | `Entity[]` |
| `findPage(options)` | `where`, `with`, `filter`, `search`, `sort`, `relatedSort`, `pagination`, `timeZone` | `PaginatedResponse<Entity>` |
| `count({ where })` / `exists({ where })` | | `number` / `boolean` |
| `countBy(options)` | `findPage`'s `where`, `filter`, `search`, `timeZone` — no `sort`, no `pagination` — and `by`, one closed-set or boolean column; the filter on `by` itself is left out | `{ total, by: Record<value, number> }`, every value a key |
| `aggregate(options)` | `where`, `filter`, `search`, `timeZone` as in `findPage`; `count` (`true`, or names each with its condition), `sum`, `avg`, `min`, `max` over columns; `by`, columns or a period of a timestamp (`{ column, unit: 'day' }`, which asks for `timeZone`); `sort`, `limit` | one row, or one per group with `by`: `{ by, count, sum, … }` |
| `insert(data)` / `insertMany(data[], { chunkSize })` | data without the key: the repository generates the table's prefixed id (`schema.id('<prefix>')`, `turystack-modeling-pattern` › `TAB-20`); a key passed in must be a well-formed id of that prefix, or the insert throws | `Entity` / `Entity[]`, the key set |
| `update(entity, { touch })` | an entity this repository loaded — writes its dirty fields only, conditioned on its loaded `updated_at` | the same `Entity`, refreshed |
| `updateById(id, data)` / `updateMany({ where, data })` | `where` required; never an entity's edit (`REP-L5`) | `Entity` / `Entity[]` |
| `upsert({ data, target, set, where })` | tenant-scoped table: `where` with the scope, always | `Entity` |
| `upsertMany({ data[], target, set, where })` | one statement; no target twice in `data`; at most 65 535 bound parameters; tenant-scoped: `where` with the scope | `Entity[]` |
| `deleteById(id)` / `deleteMany({ where })` / `deleteManyByIds(ids)` | table **without** soft delete | `Entity` / `Entity[]` / `number` |
| `softDeleteById(id)` / `softDeleteMany({ where })` / `restoreById(id)` | table **with** soft delete | `Entity` / `Entity[]` |
| `purgeById(id)` / `purgeMany({ where })` | table **with** soft delete — physical, explicit | `number` |
| `query()` / `raw(sql)` / `toEntity(row)` | what no method above says, on the current transaction | rows / rows / `Entity` |

**A tenant-scoped upsert passes `where` with the scope.** The repository does not know which column scopes a row, and without `set` the update carries every column of `data` but the key and the target — `organization_id` included. A target that is not unique per tenant would land on another tenant's row and move it: `where: (fields, { eq }) => eq(fields.organization_id, input.organization_id)` turns that into a failed call instead.

On a table with readers every method above but `insert`/`insertMany` takes
`reader` too — `findById`/`findByIdOrThrow`/`findManyByIds`, `update` and
the writes by key in their options — and `query`/`raw` are refused there
without `{ unscoped: true }` (*Readers*).

Singular acts on a PK, `Many` on a `where`. `OrThrow` throws the error the call
passes, so the not-found code is the domain's (`ARC-ERR-1`), never the
library's. `query` and `raw` return rows and add no soft-delete filter; hydrate
what they return with `toEntity`.

**`is_test` is the repository's, never the caller's.** Every table has the
column, added by the schema builder (`turystack-modeling-pattern` › `TAB-17`).
`insert`, `insertMany`, `upsert` and `upsertMany` stamp it from the test
context — `true` inside a test, `false` outside — as they stamp `created_by`; a
value in `data` or `set` is refused before the query runs. No use-case, route or
seed writes it, and nothing changes it after the insert.

**Outside a test, a test row does not exist.** No read answers it, no count adds
it, no write lands on it, on every environment: nothing in the product filters
`is_test`. Inside one, reads see the test's rows and the real ones. The mark is
the context's (`runInTest` of `@turystack/nestjs-context`): a request that
proves its run opens it, an event carries it to the worker, and a job started by
the clock has none. A webhook of a provider arrives with none either, so its
handler asks the row it names — `isTestRow({ where })` of the repository — and
runs the rest inside `runInTest`. Only hand-written SQL (`raw`, an alert source)
filters by itself: `not is_test`.

### Injecting a table

```typescript
import { Injectable } from '@nestjs/common'
import {
  InjectRepository,
  type Repository,
  Transactional,
} from '@turystack/nestjs-database'

import { orderExceptions } from '../../../support/order.exceptions'
import type { CancelOrderInput } from './cancel-order.types'

@Injectable()
export class CancelOrderUseCase {
  constructor(
    @InjectRepository('order') private readonly orderRepository: Repository<'order'>,
  ) {}

  @Transactional()
  async execute(input: CancelOrderInput) {
    const order = await this.orderRepository.findByIdOrThrow(
      input.order_id,
      () => new orderExceptions.notFound({ resource_id: input.order_id }),
    )

    order.checkIfBelongsToOrganization(input.organization_id)
    order.cancel()

    return this.orderRepository.update(order)
  }
}
```

- `Repository<'order'>` is derived from the schema and the registration —
  the only thing written is the table's name, in the token and the type.
- The field is the type's full name, `orderRepository` (`PRJ-8`). The earlier
  rule — the field named after the table, `order` — is revoked: it put the
  table and the entity under one name in the same method, and `order` read as
  the row half the time.
- The constructor holds the context's repository and no other table's, so
  what the operation can write reads from one line — and only a table its
  domain owns (`REP-10`, `UC-8`).
- A multi-table aggregate (`REP-4`): read the root with `with`, which hydrates
  each relation by its own table's registration; write every table in the one
  use-case that owns the aggregate, under `@Transactional()`.
- A read is one call with `with` (`UC-9`), and the relation may be another
  domain's: the invoice brings its `organization` (`REP-10`). One without
  `columns` arrives as its entity, at any depth; a relation with `columns`
  arrives as a plain object typed by what it picked:

```typescript
const member = await this.membershipRepository.findByIdOrThrow(
  input.membership_id,
  () => new iamExceptions.memberNotFound({ resource_id: input.membership_id }),
  {
    with: {
      role: true,
      user: { columns: { user_id: true, name: true, email: true } },
    },
  },
)

member.role.checkIfAssignable()
member.user.email
```

  `member.role` is a `Role` entity with its guards; `member.user` is
  `{ user_id, name, email }`, typed from the user's schema — no `User`, since a
  partial entity would carry guards over fields it does not have.

### Writing an entity back

Every entity a read or a write hands out is tracked (`06-entities.md` ›
`ENT-L4`). The entity's edit method assigns; `update(entity)` writes what
changed (`REP-12`, `REP-L5`):

```typescript
role.rename(input.name)

const roleDirty = role.isDirty()

if (!roleDirty) {
  return role
}

const roleChanges = role.changes()
const roleUpdated = await this.roleRepository.update(role)
```

- **Only dirty fields.** Each field is compared with its loaded value by
  content — a `Date` by instant, a list or a json object at every depth,
  `null` the same as `undefined`. Nothing dirty: no statement, no `updated_at`
  bump, the entity back as it is. A field cleared to `undefined` is written
  `null`, so an edit method assigns only the fields its input carries
  (`ENT-10`) — the pass-through of *Undefined is skipped* is for `insert` and
  `updateById`, not for an entity.
- **The guard is the use-case's.** `const roleDirty = role.isDirty()` and
  `if (!roleDirty)` before the write is
  what keeps a request that changes nothing from publishing an event
  (`EVT-13`); `update` alone would skip the statement and still return.
- **Optimistic.** The `UPDATE` is conditioned on the `updated_at` the entity
  was loaded with, to the millisecond. A row another write changed since is
  refused with `DatabaseStaleRecordError` (409, `database.stale_record`) and
  nothing is written. The request answers it; a retry reads again.
- **Same instance back**, refreshed from the written row (`updated_at`,
  `updated_by`) with a fresh snapshot — `changes()` is empty after it, so it is
  taken **before** the call.
- **`touch: true`** writes the version even with nothing dirty: an aggregate
  whose change went through another table (a role's permissions in
  `role_permission`) still moves its root's `updated_at`, so the next event's
  `identifier` is new (`EVT-7`).
- **Refused.** An entity this repository did not load — built with `new`,
  rebuilt by superjson from a payload — throws `UntrackedEntityError`; a key
  or `updated_at` changed on the entity, a dirty field that is not a column,
  an entity of another table, all throw. A missing row is `RecordNotFoundError`.

`updateById` and `updateMany` stay for writes that are not an entity's edit: a
bulk transition, a system column no rule owns (`last_signed_in_at`). An edit a
rule guards goes through the entity, or its event has no `changes` to carry.

### `updated_at` is the repository's

On a table with `updated_at`, the repository stamps it and no caller does
(`REP-12`):

- **Insert** — the clock, truncated to the millisecond, unless the insert
  passes a value (an import keeps its history).
- **Every update** — `update(entity)`, `updateById`, `updateMany`, an
  upsert's conflict set, `softDeleteById` and `restoreById` — as
  `date_trunc('milliseconds', greatest(clock_timestamp(), updated_at + 1 ms))`,
  evaluated on the locked row: strictly increasing per row even under
  concurrent writes, and exactly the millisecond the returned `Date` holds. So
  `(row id, updated_at)` names one write, which is what an update's event
  `identifier` is built from (`EVT-7`).
- **Refused in data.** An `updated_at` in an update's `data` or an upsert's
  `set` throws before the query runs; an upsert's default `set` leaves it out.
  A write whose every key is `undefined` stamps nothing.

No migration adds an `updated_at` trigger: the library already keeps the rule
on every path that writes through it.

### Relations constants

When several operations read an aggregate with the same `with`, the block is a
constant in the entity's `*.constants.ts` (`PRJ-12`), typed against the schema
with `RepositoryWith<'<table>'>`, so a renamed relation or column fails where
the constant is written, not in the reads that spread it: **[REP-L3]**

```typescript
import type { RepositoryWith } from '@turystack/nestjs-database'

export const INVITATION_RELATIONS = {
  role: { columns: { key: true, name: true } },
  workspace: { columns: { name: true, workspace_id: true } },
} as const satisfies RepositoryWith<'invitation'>
```

### Registering a table

The domain declares its tables' entity and soft delete once, in
`src/database.tables.ts`; the app's root spreads every domain's registration
into `DatabaseModule.register`. The entity's constructor is the mapping
(`REP-5`) — `06-entities.md` › *Registration*.

```typescript
import {
  defineDatabaseTables,
  type InferDatabaseTables,
} from '@turystack/nestjs-database'

import { databaseSchema } from '@acme/database'

import { OrderEntity } from './order.entity'
import { OrderItemEntity } from './order-item.entity'

export const orderTables = defineDatabaseTables(databaseSchema, {
  order: { entity: OrderEntity, softDelete: 'deleted_at' },
  order_item: { entity: OrderItemEntity },
})

declare module '@turystack/nestjs-database' {
  interface DatabaseTableRegistry extends InferDatabaseTables<typeof orderTables> {}
}
```

A table with no entity (a pivot, a log) is allowed and returns the row. A table
a use-case returns to its caller has an entity (`UC-6`).

### Readers

A table that controllers of more than one audience reach — the console reads
an organization's invoices, the customer app a person's, the backoffice all of
them, a consumer the ones it settles — declares once which rows each kind of
reader sees, and the repository applies it to every call (`REP-13`). The
declaration lives in the domain that owns the table, beside its
`database.tables.ts`, in `src/database.readers.ts`:

```typescript
// domains/billing/src/database.readers.ts
import type { PrefixedId } from '@turystack/nestjs-database'
import { defineReaders } from '@turystack/nestjs-database'

import { tables } from '@acme/database'

export const billingInvoiceReaders = defineReaders(tables.billing_invoice, {
  operator: () => undefined,
  system: () => undefined,
  team: (fields, reader, { eq }) =>
    eq(fields.seller_organization_id, reader.organization_id as PrefixedId<'org'>),
  person: (fields, reader, { eq }) =>
    eq(fields.buyer_user_id, reader.user_id as PrefixedId<'usr'>),
})

export const storeReaders = defineReaders(tables.store, {
  operator: () => undefined,
  system: () => undefined,
  team: (fields, reader, { eq }) =>
    eq(fields.organization_id, reader.organization_id as PrefixedId<'org'>),
  person: (fields, _reader, { eq }) => eq(fields.status, 'published'),
  public: (fields, _reader, { and, eq, related }) =>
    and(eq(fields.status, 'published'), related.members.some()),
})
```

```typescript
// domains/billing/src/database.tables.ts
export const billingTables = defineDatabaseTables(databaseSchema, {
  billing_invoice: { entity: InvoiceEntity, readers: billingInvoiceReaders },
})
```

- **Each entry answers one kind.** It receives the table's columns, the reader
  typed by its kind and the `where` operators, and returns that reader's
  filter. `undefined` is no filter — every row. A kind the table does not
  declare is refused: the invoice above has no `public` entry, so a public
  surface cannot read it at all, by construction.
- **Only the kinds the table is read by.** The invoice declares `operator`,
  `system`, `team` and `person` — no `public`: no surface reads it without a
  session. The type narrows a call's `reader` to the declared kinds, and
  `readerFromContext(context, 'team')` is `ReaderOf<'team'>`, so passing a
  kind the table does not declare is a compile error, and at runtime a
  refusal.
- **A rule over another table is `related`** (*Filtering by a related table*):
  a store is public only while it is published and has a member. A kind that
  sees no row at all answers `never()`.
- **The cast of an id.** A reader carries its ids as plain strings — it comes
  from a session or a queue message, not from a column — and an `idRef`
  column is typed by its prefix, so the comparison casts:
  `reader.organization_id as PrefixedId<'org'>`, `reader.user_id as
  PrefixedId<'usr'>`. The cast says which table's key the session's id is; it
  never converts a value.
- **Where it applies.** Every read — `findFirst`, `findFirstOrThrow`,
  `findMany`, `findById`, `findByIdOrThrow` (the reader in the third argument,
  `findByIdOrThrow(id, notFound, { reader })`), `findManyByIds`, `count`,
  `exists`, `countBy`, `findPage` (before the cursor: a page never ends on,
  nor counts, a row outside) — and the lock of `lock: 'update'` (a row the
  reader cannot see is never locked). Every write: by `where`
  (`updateMany`, `softDeleteMany`, `deleteMany`, `purgeMany`), by key
  (`update(entity, { reader })`, `updateById`, `softDeleteById`,
  `restoreById`, `deleteById`, `deleteManyByIds`, `purgeById`) and the upserts.
  Every relation of `with` whose table declares readers is filtered by that
  table's filter for the same reader, at any depth — a `one` relation the
  reader cannot see comes back `null` (below). An insert given a reader, and
  every upsert, checks that the row it wrote is one the reader can read. The call's own
  `where`, the soft-delete filter and the i18n fields keep working, ANDed
  with it.
- **Refused, never degraded.** A table with readers refuses a call with no
  `reader`, a kind it does not declare and a malformed reader (`team` without
  `organization_id`). A table without readers refuses a `reader` — it would
  filter nothing and look safe. A write by `where` whose predicate is empty
  stays refused: the reader narrows a write, it never stands in for it. The
  `reader` is optional in the type; the refusal of a missing one is at runtime,
  and the database case is what catches it.
- **The result.** What the reader cannot see does not come back: one row is
  `undefined`, so `findByIdOrThrow` throws the caller's 404; a list is `[]`; a
  page is empty. The entity checks nothing about it (`ENT-11`).

**The paths the filter treats differently, and what the use-case does.** The
repository filters what it reads and what it writes; these paths reach a row
another way, and each has its answer:

| Path | What the repository does | What the use-case does |
|---|---|---|
| A write by key — `update(entity)`, `updateById`, `softDeleteById`, `restoreById`, `deleteById`, `deleteManyByIds`, `purgeById` | ANDs the key with the reader's filter: another tenant's row is `RecordNotFoundError`, as a key that matches nothing; `update(entity)` never calls it stale | passes `{ reader: options.reader }` on the write too — and reads the row first through a filtered read (`findFirstOrThrow({ reader, where }, notFound)`) whenever the action has a rule to check, so the person gets the domain's 404 and the guard runs on what they may see |
| An insert — `insert`, `insertMany` | takes an optional `reader`; given one, it checks the written row is one that reader can read and undoes the insert otherwise (`WITH CHECK`, in a savepoint) | passes `reader: options.reader`, so a row written for another organization fails instead of landing; writes the scope column from the session, through the input (`organization_id` filled by the controller from the profile, `ARC-SEC-1`); a parent the row hangs from is read first with the reader, so another organization's parent is a 404 before anything is written |
| An upsert — `upsert`, `upsertMany` | requires the reader; filters the `DO UPDATE … WHERE` — a conflict with a row the reader cannot see updates nothing and the call fails (`RecordNotCreatedError`) — and checks the row it inserted or updated is readable by it, undoing it otherwise (`WITH CHECK`, in a savepoint) | passes the reader, and the scope in `where` on a target unique across tenants (*Upserts on a tenant-scoped table*) — the failed call is the answer, never retried as an insert |
| `query()` and `raw()` | apply no reader, so on a table with readers they are refused unless the call says `{ unscoped: true }` | never serve a read a person sees through them; `unscoped: true` only where the call means every row — a job reading as the system, the operator's report — and then the SQL carries its own scope, proved by a database case that another organization's rows stay out |
| The rows of `with` | filters every relation into a table with readers by the same reader: a `many` relation loses the rows the reader cannot see; a `one` relation is filtered in the same statement and comes back `null` when the reader cannot see it — typed `\| null` even on a `NOT NULL` key. Refuses a `with` into such a table from a call with no reader, or for a kind it does not declare (checked before a write writes) | treats the `null` of a `one` relation as "not visible to this reader": the response types it nullable and the screen renders that state, never assumes the related row is there; declares the kind on the related table, or reads that relation in its own use-case — never widens the related table's readers to make the `with` pass |
| A batch by keys — `deleteManyByIds` | with a reader, all or nothing: a key the reader cannot see fails the whole call, nothing deleted | passes the reader, and treats the failure as the 404 of the batch — never retries with the keys that passed |
| `extras` (computed columns) | on a table with readers, refused unless `unscoped: true` | picks columns and relations instead; `unscoped` only where the call means every row, as for `query`/`raw` |
| A root table without readers | takes a `reader` only alongside `with`, where it filters the relations — never the root | passes the reader when the `with` reaches a table with readers; the root's scope stays in its `where` |

The repository's refetch after a write with `with` reads the root by the key
it just wrote, unfiltered, and filters its relations by the call's reader.
DynamoDB tables declare no readers; their key path is scoped by its partition.

### Filtering by a related table

The `where` of every read, count and write by predicate, of a `many` relation
in `with` and of `defineReaders` receives, beside `and`, `eq` and `or`, the
three operators that keep a filter out of `sql` (`REP-L6`):

```typescript
where: (fields, { addMinutes, and, eq, lt, never, related }) =>
  and(
    // the invoice has a paid line of a service, and none under refund
    related.lines.some((line, { and, eq, related }) =>
      and(
        eq(line.status, 'paid'),
        related.product.some((product, { eq }) => eq(product.kind, 'service')),
      ),
    ),
    related.refund_requests.none(),
    // nobody signed in: no row
    input.user_id === null ? never() : eq(fields.buyer_user_id, input.user_id),
    // due, counting the tolerance of the row
    lt(addMinutes(fields.due_at, fields.tolerance_minutes), now),
  )
```

- **`related.<relation>.some(condition?)` and `.none(condition?)`** — a row of
  that relation meets the condition, or none does; with no condition, there is
  one, or there is none. The relation is the one the schema declares, `one` or
  `many`, so the join is never written; a missing one is declared in the
  schema. The callback receives the related row and its own operators, `related`
  included, and still reads the outer `fields`: "no payout paid after this one"
  is `related.seller.none((_seller, { related }) => related.payouts.some((after,
  { gt }) => gt(after.created_at, fields.created_at)))`. A relation of the table
  to itself is the same, with no alias to write.
- **A removed row does not count**, at any level, in `some` or in `none`.
  `related.organization.some(undefined, { withDeleted: true })` counts it, for
  that relation alone, and it is a decision a review reads.
- **The related table's `readers` are not applied**: the filter decides which
  rows of the root come back and shows nothing of the related one. When who may
  see the related row matters to the answer, the condition says it.
- **`never()`** is the branch that must match nothing. An empty predicate is not
  it: `undefined` is no filter — every row.
- **`addMinutes(column, minutes)`** moves a timestamp by a number or by a
  numeric column of the row; null minutes count as zero, a null date matches
  nothing.
- **A search over columns of another table** is `searchCondition` inside the
  `related`: `related.buyer.some((buyer) => searchCondition({ name: buyer.name },
  search))`. For one value, `matchesTerm(value, term, mode)`, `mode` being
  `contains` · `starts_with` · `exact`; both come from
  `@turystack/nestjs-database/postgresql`. Accents and case never count, on
  either side, and the term is literal. `escapeLike` serves only a `like` over
  text with no accents — a phone, a code.
- **Where they are absent**: the `targetWhere` of an upsert, a `one` relation in
  `with` and a DynamoDB table.
- **In a test**, `readQuery` reads the three back as data
  (`{ some: ['lines', …] }`, `{ never: true }`), so a use-case's test asserts the
  filter and never the SQL.

What they cannot say stays in `sql`: an aggregation ("fewer confirmed than the
minimum"), `lateral`, `distinct on`, a lock, a subquery correlated by a computed
value. There the names still come from the schema, so a renamed column fails the
build and not the query:

```typescript
const eventParticipant = tables.event_participant

where: (fields, { sql }) =>
  sql`(select count(*) from ${eventParticipant} where ${eventParticipant.event_id} = ${fields.event_id} and ${eventParticipant.status} = 'confirmed') < ${fields.minimum_participants}`
```

The same table twice in one `sql` takes a typed alias — `const previous =
alias(inspection, 'previous')` of `drizzle-orm/pg-core`, then `` sql`… from
${inspection} as ${previous} where ${previous.created_at} < …` ``. Without it,
both name the same row and the condition compares the row with itself.

### Soft delete

A table registered with `softDelete: 'deleted_at'` (`REP-3`):

- every read adds `deleted_at IS NULL`; `{ withDeleted: true }` is the
  explicit way out, and it is a decision a review reads;
- a `one` relation in `with` reads the row it points at even when removed
  (the reference still holds: a product of a removed organization names it);
  a `many` relation, like the root, keeps only live rows — so no `?? ''` or
  `name: ''` covering a relation that "may be null";
- removal is `softDeleteById`/`softDeleteMany`, undone by `restoreById`;
- `deleteById`/`deleteMany`/`deleteManyByIds` are absent from the type — a
  physical delete does not compile;
- physical removal is `purgeById`/`purgeMany`: a test cleanup, a retention job,
  an erasure request (`ARC-DAT-3`, `ARC-DAT-4`) — never an operation's normal
  path.

### Row lock

Two owners removing each other at once both read two owners, both pass "another
owner remains" and both delete — the organization is left with none. The rows
the check counts are locked before the check reads them (`REP-11`), in the
use-case that runs the check, which owns the transaction the lock lives in:

```typescript
@Transactional()
async execute(input: DeleteMembershipInput): Promise<Membership> {
  await this.membershipRepository.findMany({
    columns: { membership_id: true },
    lock: 'update',
    where: (fields, { and, eq, isNull }) =>
      and(eq(fields.organization_id, input.organization_id), isNull(fields.workspace_id)),
  })

  const membership = await this.membershipRepository.findByIdOrThrow(input.membership_id, notFound, { with: MEMBER_RELATIONS })
  membership.checkIfCanRemove(membership.ownershipOf(membership), membershipWithinReach)
  // delete, publish, return membershipDeleted
}
```

- On a table with readers the lock read carries `reader: options.reader` like
  any read, and locks only what that reader sees; the example's `membership`
  is read by one audience.
- `lock: 'update'` on `findByIdOrThrow`/`findFirst`/`findFirstOrThrow`/`findMany` is
  `SELECT … FOR UPDATE` on every row the `where` matches, in key order; the
  second caller waits, then reads what the first committed. Outside a
  transaction the library refuses it. DynamoDB has none — a condition on the
  write.
- What two processes compete for is not always a row: a file, a session at a
  provider, a device. There is nothing to lock in the database, and it is `@Lock`
  or `LockService` of `@turystack/nestjs-lock` (`ARC-CON-12`), on its own table,
  `<stage>-<project>-lock`. Work that can outlast `timeToLiveMilliseconds` takes
  it with `LockService.lock` and calls `renew()` between its steps — `@Lock` has
  no handle for it —, and lets `LockLostError` stop the work.
- A sequence — the number of an invoice, an order, a label — is a counter
  column or table read with `lock: 'update'` in the transaction that uses the
  number, with the unique constraint of the rule behind it.
- Lock the rows the rule counts, in the use-case's own context (`UC-8`) — not a
  parent row of another context reached for the purpose.
- A write is not a lock. `updateMany({ data: { updated_at: now } })` would hold
  the row too, but it changes the column every reader trusts as "last edited",
  and the use-case that makes it then publishes a change that never happened
  (`EVT-13`) — the repository refuses an `updated_at` in a write's data anyway
  (`REP-L5`).

### Advisory lock

A rule that counts rows has nothing to lock when the row it would refuse does
not exist yet: two requests creating the eleventh product of a plan that allows
ten both count ten, both pass and both insert. A row lock cannot serialize them —
there is no row — and a constraint cannot say "at most N". The use-case takes a
transaction advisory lock keyed by the rule and the scope before it counts, in
the transaction that inserts; the second caller waits until the first commits,
then counts eleven (`ARC-CON-4`). `advisoryLock` of
`@turystack/nestjs-database/postgresql` takes it:

```typescript
import { advisoryLock } from '@turystack/nestjs-database/postgresql'

@Transactional()
async execute(input: CreateProductInput, options: CreateProductOptions): Promise<Product> {
  await advisoryLock(PRODUCT_LIMIT_LOCK, input.organization_id)

  const activeProducts = await this.productRepository.count({
    reader: options.reader,
    where: (fields, { and, eq }) =>
      and(eq(fields.organization_id, input.organization_id), eq(fields.status, 'active')),
  })

  Product.checkIfUnderPlanLimit(activeProducts, input.plan_limit)

  return this.productRepository.insert({ name: input.name, organization_id: input.organization_id })
}
```

- `advisoryLock(a, b)` is `pg_advisory_xact_lock(hashtextextended(<keys>, 0))`:
  the keys, each prefixed by its length (so `('ab', 'c')` and `('a', 'bc')`
  never meet), hashed to one 64-bit key (PostgreSQL 11 or later). It is
  transaction-level only: commit or rollback releases it (a savepoint ending
  does not), nothing unlocks it by hand, and it stays correct behind
  PgBouncer in transaction mode.
- **It refuses to run outside a transaction**, as `lock: 'update'` does — the
  lock would end with its own statement and hold nothing. The method carries
  `@Transactional()`, or the orchestrator that calls it does. What proves the
  exclusion is a database case that races two committed calls
  (`{ meta: { committed: true } }`, `12-testing.md`) and sees one refused —
  only the database decides it (`ARC-TST-4`).
- The keys are the rule and the scope: a string constant naming the limit,
  in the entity's `*.constants.ts` (`PRJ-12`) —
  `export const PRODUCT_LIMIT_LOCK = 'catalog.product_limit'` — and the
  organization's id. One lock per
  rule and scope — never one for the whole table, which would queue every
  organization behind one another. One or two non-empty string keys; anything
  else throws.
- At 64 bits two different keys sharing a lock is negligible, not
  impossible: for `advisoryLock` it would only serialize more than needed;
  for `tryAdvisoryLock` it is a false "held", and the run skips a round that
  was free — the next one catches up.
- Prefer `lock: 'update'` whenever a row exists to lock (*Row lock*); the
  advisory lock is for the count with no row behind it — and it is taken by
  the use-case that counts, never as a lock on a parent row of another context
  taken in the orchestrator for the purpose (`REP-11`).
- A scheduled run that must not overlap the previous one (`ARC-DEL-7`) picks
  by what it does (`ARC-CON-12` › the job tree):
  - **the whole run fits one transaction with no external call** — the
    `@Transactional()` use-case tries the lock first with `tryAdvisoryLock`
    (`pg_try_advisory_xact_lock`), which answers `false` at once when another
    run holds it, and returns:

    ```typescript
    import { tryAdvisoryLock } from '@turystack/nestjs-database/postgresql'

    const lockTaken = await tryAdvisoryLock(SETTLE_INVOICES_JOB)

    if (!lockTaken) {
      return
    }
    ```

  - **the run calls a provider, sends a message or is a batch** — never one
    long transaction to keep that lock (`ARC-CON-3`, `ARC-CON-2`). A lease row
    instead: a table keyed by the job's name with `locked_until`, claimed by
    one statement in a short transaction of its own —
    `updateMany({ where: name = job and locked_until < now, data: { locked_until: now + lease } })`
    returns the row when the claim won and nothing when another run holds it;
    the run then works outside any transaction and sets `locked_until` back to
    `now` when it ends, and a run that crashed lets the lease expire. `now` is
    the injected clock (`ARC-TOP-7`). Or claim item by item:
    `` raw(sql`select ${job.job_id} from ${job} where … for update skip locked limit 1`) `` in each item's own
    short transaction, its effect keyed per item (`IDP-1`), so two runs split
    the work instead of excluding each other.
- A session-level lock (`pg_advisory_lock`) is never used: behind a pooler in
  transaction mode the session outlives the request and the lock stays with a
  connection somebody else is now using. The helper takes only the
  transaction-level form.

### A slow read

In this order, each one measured before the next (`ARC-CON-12`):

1. the index the query is missing;
2. a table with the answer ready, which a routine or a consumer refreshes — a
   read model, in Postgres, declared in the model like any table (`ARC-CON-9`);
3. on an API that is one process, a memo in memory, with its time to live;
4. several processes that must see the same value: `CacheService` of
   `@turystack/nestjs-cache`. Its key carries the tenant, and the write that
   changes the value invalidates it (`ARC-CON-9`). It lives on a DynamoDB table
   of its own, `<stage>-<project>-cache`.

A write that makes one entry stale deletes its key. One that makes many stale
drops a group, named when each entry is written:

```typescript
@Cache.Get<[ListOrdersInput]>(
  ([input]) => `${input.organization_id}:orders:${input.page}`,
  { groups: ([input]) => `${input.organization_id}:orders`, timeToLiveSeconds: toWholeSeconds(minutes(5)) },
)

@Cache.DeleteGroups<[CreateOrderInput]>(([input]) => `${input.organization_id}:orders`)
```

`cacheService.set(key, value, { groups })` and `cacheService.deleteGroups([…])`
are the same outside a decorator. A pattern (`delete(['…:orders:*'])`) is refused
on DynamoDB, which would have to read the whole table.

### Lists

Every list served to a client is `findPage` (`REP-L1`), and every collection a
route answers is a list: a bare array or a `{ data }` with no `meta` is a list
that grows without bound and a consumer that cannot ask for the next page. Only a
small join of ONE item — `invoice.lines`, `product.photos` — stays embedded in
that item; `gate:list-paginated` reads the published documents. The endpoint parsed the
query with `QuerySchema` (`02-schemas.md`); the use-case maps each param to its
column, one line per field, and passes each value as it arrived (`ARC-CTR-8`):

```typescript
const COLUMN = {
  amount: 'total_cents',
  created_at: 'created_at',
  customer_email: 'email',
  number: 'number',
} as const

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
```

The whole use-case, with its input type, is `04-use-cases.md` › *Lists*.

- `where` is the scope, from the authenticated context (`ARC-SEC-1`); `filter`
  is what the client chose. The two never trade places. The object form
  (`{ organization_id }`) is column equality, and it throws when a value is
  `undefined` instead of dropping the key — so a missing scope fails loudly and
  never widens the read to every tenant. A `null` is not missing: it reads
  `IS NULL`, so a scope typed `string | null` (a session with no organization
  chosen yet) never reaches it (`ARC-SEC-1`). The scope is required in
  the input; a read across organizations is its own use-case
  (`turystack-modeling-pattern` › `SCP-6`), never a `=== undefined` switch in this one.
- On a table with readers (*Readers*) the scope is the reader instead: the
  list passes `reader: options.reader` and no `where` of its own, the console
  reads its organization's page, the customer app the person's and the
  backoffice every row, through one use-case — and a call with no reader is
  refused, so the scope still cannot be forgotten.
- The output is the `PaginatedResponse` the response schema publishes; the
  controller returns it untouched (`03-controllers.md`).
- Page or cursor follows the query: page mode counts, cursor mode walks a
  keyset with the PK as tie-breaker. DynamoDB is cursor-only, and its query
  schema is `CursorPaginationSchema`.
- `findMany` with `limit`/`offset` never serves a paginated list: it has no
  total, no cursor and no meta.
- The counts beside a list — a badge per status tab, a KPI card per state —
  are `countBy` with the same `where` and the same mapped values as the
  `findPage` they label (`03-controllers.md` › `CTL-13`): one statement for
  every slice, never `findPage` once per value, never `query()` with a
  hand-written `GROUP BY` (`REP-L1`).
- **A number is asked from the database, never from the rows** (`REP-L1`). How
  many there are is `count`; how much they add up to, per state or per day, is
  one `aggregate`, with the list's own `where`, `filter` and `reader`:

```typescript
const salesByDay = await this.orderRepository.aggregate({
  by: { day: { column: 'paid_at', unit: 'day' } },
  count: true,
  sum: ['total_cents'],
  filter: { paid_at: query.paid_at },
  sort: [{ direction: 'asc', field: 'by.day' }],
  timeZone: input.time_zone,
  where: { organization_id: input.organization_id, status: 'paid' },
})
// [{ by: { day: '2026-03-02' }, count: 12, sum: { total_cents: 184000 } }, …]
```

  The day is the zone's, so a sale at 23:30 falls where the store closed it. A
  day with no sale has no row.
- `findPage`'s `sort` takes the columns of its own table and, declared in
  `relatedSort`, a column of a relation to one — another domain's included
  (`REP-10`). A page sorted in memory is wrong: the next one is not there to
  compare.

```typescript
return this.billingInvoiceRepository.findPage({
  relatedSort: {
    organization_name: ({ organization }) => organization.name,
  },
  sort: query.sort, // `organization_name`, or any column of the invoice
  // …
})
```

  No index serves an order that lives in another table: narrow the list by its
  `where` first. A list always opened in that order keeps the value in a column
  of its own.
- `findPage`'s `search` is a column match (`contains`, `starts_with`,
  `exact`), not ranked text. When the screen needs relevance, typos, facets or
  several entities in one box, it is a search, not a list (`16-search.md` ›
  `SRC-5`).

### Undefined is skipped

Every write of the library that takes data — `insert`, `insertMany`, both
upserts, `updateById` and `updateMany`, Postgres and DynamoDB — drops a key
whose value is `undefined` before it reaches the engine (`REP-L2`). An optional
field of an input or a body is therefore handed on as it is; the types accept
it (`UpdateInput` declares each column `?: T | undefined`), and an update whose
every key is `undefined` writes nothing and answers the row as it is.
`update(entity)` takes no data: it writes the entity's dirty fields, and a
field the entity cleared to `undefined` is written `null` — so the entity's
edit method is where an absent input keeps its field (*Writing an entity
back*).

```ts
// ✅ the use-case hands the optional fields on
return this.userRepository.insert({
  email: input.email,
  locale: input.locale,
  name: input.name,
  time_zone: input.time_zone,
})

// ✅ the controller too
return this.updateProfile.execute({
  locale: body.locale,
  name: body.name,
  user_id: profile.user_id,
})
```

`gate:no-undefined-spread` reads the project's `domains/` and `apps/api/` and
flags the conditional spread that builds a key around `undefined`.

### i18n fields

A field declared `schema.i18nText(LOCALES)` (turystack-modeling-pattern) needs nothing from the use-case beyond the text:

```ts
// create / update — the text as typed, no locale
await this.productRepository.insert({ organization_id: input.organization_id, name: input.name })
await this.productRepository.updateById(id, { name: input.name }) // same text: nothing changes; other text: translations dropped, re-requested

// read — a plain string in the request's locale (x-locale → the person's locale → Accept-Language), the reference until translated
const product = await this.productRepository.findByIdOrThrow(id, notFound)
return { ...present(product), i18n: contentLocales(product) } // { name: { locale, source_locale, translated } }

// edit form — the reference, whatever the reader's locale
const editable = await readReference(() => this.productRepository.findByIdOrThrow(id, notFound))

// lists — name the field; the repository reads name_<locale>, the indexed column
return this.productRepository.findPage({ sort: [{ field: 'name', direction: 'asc' }], search, pagination })
```

The domain registers what the text is, for the translator, in `defineDatabaseTables`: `i18n: { name: { context: 'Name of a product' }, description: { format: 'markdown' } }`. The workers app plugs `TranslationHandler` (`@turystack/nestjs-database/translation`); a role of `AiModule` (`@turystack/nestjs-ai`) makes the call; the `store` of either is optional, and only a daily ceiling or a cache every worker shares asks for one (`CacheService`). An AI provider charges for every text, so the automatic translation waits for a person's ok (`turystack-harness` › `HRN-54`, `AI translation` in the decision); until then `TRANSLATION_PROVIDER` is `none`, and the config declares no `TRANSLATION_MODEL` and no provider key. A list read with no locale sorts, filters and searches by the reference.

### Database placement

- `packages/database`, shared by every app and by the migration CLI. It is a
  package rather than a folder in the API because a handler app, a second API
  and drizzle-kit all read the same schema.
- Schema, relations, migrations, config and augmentation follow the
  `@turystack/nestjs-database` documentation; this skill does not replicate its
  API. Each domain registers its own tables (*Registering a table*).
- A table's definition in code is the source, and the migration brings the
  database to it: `database:migrate:postgres`, then `database:migrate:dynamodb`
  when the project has DynamoDB tables. What would lose data is a script
  outside the project, run alongside the deploy.

Before adding a migration, assess expand/contract compatibility, backfill, lock
and operational rollback. Do not mix a destructive change with code that still
depends on the old column.

### Worked example · renaming a column without a window

A rename is the smallest change that can take an API down, because for a few
minutes two versions of the code are live at once and they disagree about the
schema. `ARC-CTR-6` says both versions coexist while a consumer remains, and
`REP-9` says the migration ships compatible with the rollout. That means one
rename is **three deploys**, never one:

```text
                    database                    code that is live
expand    ①  add `full_name`, nullable      old code: writes `name`
             no backfill yet                new code: writes both, reads `name`
             ↑ safe to roll back — nothing reads the new column yet

backfill  ②  copy name → full_name          same code as ①
             in batches, no table lock       reads still served by `name`
             ↑ safe to re-run; it is idempotent by construction

contract  ③  drop `name`                    code: writes and reads `full_name`
             after the backfill is verified  and no longer mentions `name`
             ↑ the only irreversible step, and it ships alone
```

Three properties make it survivable, and skipping any one of them is what turns
a rename into an incident:

- **Every intermediate state is deployable.** At no point does live code depend
  on a column that does not exist yet, or on one that was just dropped.
- **The backfill is restartable.** It processes in bounded batches
  (`ARC-DEL-6`), and running it twice produces the same result — which is what
  lets you stop it mid-flight when the load says so.
- **The destructive step is alone in its deploy.** Bundled with a feature, its
  rollback drags the feature back with it, so nobody rolls back and the incident
  gets longer.

Adding a `NOT NULL` column follows the same shape: add nullable, backfill,
*then* add the constraint. Adding it non-null in one step locks the table and
fails the moment an old row cannot satisfy it.

### What the library already answers

- **A write that lost the race to a unique index** — `violatesUnique(error,
  '<constraint>')` (`@turystack/nestjs-database`) tells it from every other
  failure, and the use-case throws its own catalogue code; never a
  comparison of the message or of `23505` by hand.
- **A relation the row always has** — `with: { buyer: { required: true, columns:
  { name: true } } }` reads as never null, so no use-case checks it; a row
  without it is broken data and the read fails naming the relation.
- **A filter by a related table, a condition nothing meets, minutes added to a
  column, a search over another table's columns** — `related`, `never()`,
  `addMinutes`, `searchCondition`/`matchesTerm` (*Filtering by a related table*);
  never a hand-made `%${term}%`, where a `_` typed by the person matches
  everything.

### ❌ Never do

- `[PRJ-8]` Inject `@InjectRepository('order') private readonly order: Repository<'order'>` — the field is `orderRepository`.
- `[REP-1]` Write `order.repository.ts` — an interface, a wrapper or a class that forwards to `Repository<'order'>`.
- `[REP-1]` Give persistence a business verb: `activateOrder`, `cancelOrder`, `findOrdersToRemind`.
- `[REP-2]` Decide a business rule inside a `where` instead of in the entity.
- `[REP-3]` Register a table with `deleted_at` and no `softDelete`, read it `withDeleted` without saying why, or purge on an operation's normal path.
- `[REP-5]` Hide the row → entity difference behind a cast or an automatic parser.
- `[REP-10]` Inject another domain's repository, or write its table through `raw`: to show its data, `with`; to change it, a flow over that domain's public use-case (`04-use-cases.md` › *Flows and steps*).
- `[UC-9]` Read a relation with a second repository or a `findById` per row — `with` reaches it in the same statement.
- `[REP-L3]` Declare `export const MEMBER_RELATIONS = { … } as const` with no `satisfies RepositoryWith<'membership'>` — a typo in a relation name then reaches the database instead of the build.
- `[REP-L2]` Build a write's data or a use-case input key by key around `undefined` — `...(input.name === undefined ? {} : { name: input.name })`: the repository already skips it.
- `[REP-L1]` Serve a client list with `findMany` + `limit`, or rebuild `page`, `limit` or `sort` in a query schema.
- `[REP-L1]` Cut the page in memory — `const rows = await this.orderRepository.findMany({ where })`, then `{ data: rows.slice(offset, offset + limit), meta: { total_items: rows.length } }`: every page reads the whole table, and so does a `.filter` or a `.sort` over it.
- `[REP-L1]` Read rows to get a number — `(await this.orderRepository.findMany({ where: { organization_id: input.organization_id } })).length`, or a `reduce` over them: `count`, `aggregate`.
- `[REP-L1]` Answer a collection as a bare array or as `{ data }` with no pagination `meta` — `z.array(item)`, `z.object({ data: z.array(item) })` — on any method; the page is `PaginatedResponseSchema(item)`.
- `[REP-L1, CTL-13]` Count a list's slices with `findPage` per value, `count` per value with a `where` rebuilt from the query, or `query()` with a hand-written `GROUP BY` — `countBy` takes the list's values as parsed.
- `[ARC-CTR-8]` Convert a filter value between the query and `findPage` — map the name, pass the value.
- `[ARC-SEC-1]` Put the scope in `filter`, or read it from the query.
- `[REP-9]` Ship a destructive migration together with code that still reads the old column.
- `[REP-L6]` Ask for a row of another table in `sql` — `` sql`exists (select 1 from ${line} where …)` `` — instead of `related.lines.some(…)`: the join is copied from the schema by hand, and a removed row counts again.
- `[REP-L6]` Write `` sql`false` `` or `` sql`1 = 0` `` for "no row" instead of `never()`, or add `make_interval(mins => …)` to a column instead of `addMinutes`.
- `[REP-L6]` Search with `ilike` — the operator or in `sql` — or with `escapeLike` over a name: "Joao" does not find "João". `matchesTerm` and `searchCondition` do.
- `[REP-L6]` Name a table or a column as text inside `sql` — `from "order"`, `"order"."status"`, `sql.raw('"parent"')` — instead of `${order}`, `${order.status}` and a typed `alias`: a rename passes the build and breaks the query.
- `[REP-8]` Run `raw` to work around typing without justification and a test.
- `[ARC-CON-4]` Count rows and insert under a rule ("at most N per organization") with neither a row lock nor `advisoryLock` on (rule, scope) — two callers both count under the limit and both insert.
- `[ARC-CON-4]` Take the advisory lock by hand — `` raw(sql`select pg_advisory_xact_lock(…)`) `` — instead of `advisoryLock`/`tryAdvisoryLock`: `raw` runs outside a transaction without complaint, and the lock then holds nothing.
- `[ARC-CON-12]` Reach for `@turystack/nestjs-lock` to serialize a write whose rows, or whose (scope, rule), already live in Postgres; or take `pg_advisory_lock` at session level instead of the transaction-level `advisoryLock`.
- `[ARC-CON-9]` Invalidate a cache by pattern — `cacheService.delete([`${id}:orders:*`])` — or by a list of keys kept by hand: write the entries with `groups` and drop the group.
- `[ARC-CON-12]` Hold `LockService.lock` over work longer than its time to live with no `renew()` between the steps, or go on after `LockLostError`: someone else is already doing the same work.
- `[REP-12, REP-L5]` Write an edit back column by column — `updateById(role.role_id, { name: role.name })` — instead of `update(role)`: every column is written, the write is not conditioned on the version loaded, and nothing measures what changed.
- `[REP-12, EVT-13]` Call `update(entity)` with no `isDirty()` guard before it on a use-case that publishes, or take `changes()` after it — the refreshed entity reports none.
- `[REP-L5]` Pass `updated_at` in a write's `data` or `set`, set it on the entity, or add a `BEFORE UPDATE` trigger that stamps it — the repository owns the version.
- `[REP-L5]` Catch `DatabaseStaleRecordError` and write again with the same entity — the read was stale; the client reads again.
- `[REP-13]` Leave a table two audiences read without `readers`, filtering by hand in each use-case — `where: eq(fields.organization_id, input.organization_id)` here, `eq(fields.buyer_user_id, input.user_id)` there: the copy drifts, and the audience a use-case forgot reads every row.
- `[REP-13]` Call a table with readers without `reader`, or pass `systemReader()` from a request to get past it — the repository refuses the first, and the second reads every row for a person.
- `[REP-13]` Write by key on a table with readers without the reader, or skip the filtered read before an action with a rule — `softDeleteById(input.store_id)` straight from the request: the repository refuses the first, and the second answers another organization's row with the library's not-found instead of the domain's 404, the guard never run.
- `[REP-13]` Pass `{ unscoped: true }` to `query()`/`raw()` on a read a person sees, or widen a related table's readers so a `with` passes — the first reads every tenant's rows, the second shows a relation to a reader its own table would refuse.
- `[REP-11]` Hold a row with a write whose only data is `updated_at` — `updateMany({ data: { updated_at: now }, where })` — or a use-case built only to make it (`LockOrganizationUseCase`); read the rows the check counts with `lock: 'update'`.

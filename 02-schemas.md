# Schemas

**Concept.** The schema is the **source of truth** for the domain's types. It mirrors the data model, and **every** type derives from it: the entity's fields, the use-case's inputs and the controller's DTOs. It is the base of the stack — `Schema → Entity → Table registration → UseCase → Controller`.

**Only the edges have schemas.** Every schema in this file sits at one of two edges (`PRJ-6`, `turystack-architecture-pattern` › `ARC-CTR-9`): the entity's, in its domain's `{entity}.schema.ts`, and the route's, in the `{resource}.controller.contract.ts` beside the controller that serves it. Both are written in the Design; they are what the mock answers with and what the real API is proved against. The domain infers its types from its own entity schema; a use-case has internal types only (`04-use-cases.md`).

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack · Zod. The split, `XXX-n` versus `XXX-Ln`, and why an `ARC-…` law
> is cited and never restated: `turystack-backend-pattern` › *How a section is
> written*.

---

**Rules defined here:** `SCH-1` · `SCH-2` · `SCH-3` · `SCH-4` · `SCH-5` ·
`SCH-8` · `SCH-9` · `SCH-10` · `SCH-11` · `SCH-12` · `SCH-L1` · `SCH-L2` · `SCH-L3` · `SCH-L4` ·
`SCH-L5` — the law is the *Invariants* table below; every ❌ item cites the id
it violates.

**Retired ids:** `SCH-6` · `SCH-7` — retired, not renumbered. A review or
commit citing one points at a rule that no longer exists; the number is never
reused.

## 🌐 Generic pattern (portable — stack-independent)

**SCH-1 — source of truth: types are derived, never hand-written.**

The schema is the only authoritative definition of the domain's fields and types. Every downstream type — entity fields, use-case inputs, controller DTOs — derives from the schema by inference or projection. Never hand-write a type that duplicates what the schema already defines. An internal type of the domain — a seed, an actor, an operation's input — takes each field the entity already has by indexed access or `Pick` (`Pick<Role, 'key' | 'kind' | 'name' | 'description'>`), never as a bare `string`, `number` or `boolean` under the same name; a closed set comes from the contract's enum, never a literal union written again (`'environment' | 'organization' | 'platform'`); a set of keys the code declares (`PERMISSION`) is a literal union of those keys (`PermissionKey`), so a typo is a compile error instead of a `403`. **[SCH-1]**

**SCH-2 — file separation: schemas vs. types.**

Exclusive responsibilities, one file each:

- `{entity}.schema.ts`, in the domain, one of its aggregate's files (`PRJ-4`) — declares the entity's schemas: the row, its closed sets, its Identity. Exports **only schemas**, never a request or a response.
- `{resource}.controller.contract.ts`, beside its controller in `apps/api/src/controllers/{audience}/{domain}/{resource}/` (`CTL-12`) — declares what crosses the wire, derived from the entity's schema: bodies, queries, params and responses, and the routes with their mocks.
- `{entity}.types.ts`, in the domain — exports **only types** derived from the schemas. Never hand-written types.

Merging them creates circular dependencies and makes it harder to track what is a schema vs. a type, and what the table holds vs. what crosses the wire. **[SCH-2]**

**SCH-3 — the schema is a literal mirror of the table.**

The schema covers **every** field of the data model — PK, FKs, business fields, `created_at`/`updated_at`/`deleted_at`, and audit fields — and it carries each one under the **column's own name, spelled the column's own way**: `snake_case`, character for character, with nothing re-cased on the way in or out (`turystack-modeling-pattern` › `TAB-5`). The values of a closed set are the column's values, lowercase `snake_case` (`turystack-modeling-pattern` › `TAB-10`).

One column is the exception: `is_test`, which the schema builder adds to every table (`turystack-modeling-pattern` › `TAB-17`). No route reads or writes it, so an entity schema declares it only when a rule of its domain reads it.

Omitting a field leaves the stack with no source of truth for it. Renaming one is the worse failure: the field is present on both sides, agrees on neither, and nothing catches it — a mirror can be checked by pattern, a translation can only be checked by memory. **[SCH-3]**

**SCH-4 — every field carries machine-readable metadata.**

Every schema field carries inline metadata (`description` + `example` where applicable) — no exceptions. **Terse** descriptions: never "Timestamp when the product was created", "of the user", "in the global catalogue". The metadata feeds the auto-generated documentation; without it the API has no docs. **[SCH-4]**

**SCH-5 — enums and complex types extracted as named schemas.**

An enum or complex type is extracted as its own schema **before** the main schema. Never inline. The extracted schema gets the same metadata treatment. Reason: an enum schema is reusable (validation, coercion, docs), and extracting it first keeps the main schema clean. The extracted schema carries the name of the entity it belongs to — a closed set or sub-schema of `Product` is `productServiceTypeSchema` / `ProductServiceType`, never a bare `serviceTypeSchema` / `ServiceType`: a bare name reads as a concept of the whole product, collides with the next domain's set of the same word, and leaves nobody able to tell from the name which row holds it. The entity's name is its whole name: a weak entity (`turystack-modeling-pattern` › `TAB-19`) carries its context, so the sets of `NotificationDelivery` are `notificationDeliveryChannelSchema` / `NotificationDeliveryChannel` — never `deliveryChannelSchema` or `channelSchema` — and those of `ProductPrice` are `productPriceStatusSchema` / `ProductPriceStatus`, never `priceStatusSchema`. The response a route answers for it is `.meta({ id: 'NotificationDelivery' })`, never `'Delivery'`. **[SCH-5]**

**ARC-CTR-2 — relationship imported, never duplicated.**

When the schema needs to represent a relationship with another domain, it **imports** that domain's schema — it never recreates the shape inline. Duplication creates silent divergence when the related domain changes. **[ARC-CTR-2]**

**ARC-CTR-3 — Identity: lean schema for cross-domain FK joins.**

Each domain exposes an **Identity** — a lean projection of the main schema containing only the PK + key fields (`name`/`email`/`document`). The Identity:

- is declared in the entity's `{entity}.schema.ts`, in its domain (like the extracted enums);
- has a derived type in the domain's `{entity}.types.ts`;
- is the only shape used when the domain appears as an **FK join** in another entity — never the full entity (heavy/recursive join).

An FK (`organization_id`) always carries the `organization: OrganizationIdentity` field alongside it. **[ARC-CTR-3]**

**SCH-8 — field ordering.**

Inside the main schema, always in this order: **PK → FKs (+ the join's Identity field alongside) → important fields → less important fields → booleans → status → timestamps + audit**. The order mirrors the entity and the data model. **[SCH-8]**

**SCH-9 — an input field validates what the user can actually type.**

A field that arrives from a human — a request body or a form — is validated against the shape **and** against the ways that shape is wrong in practice: whitespace-only text, a blank numeric field, an amount with too many decimals, a date the calendar does not have, a document whose check digits do not close. A type check that accepts `'   '` as a name is not validation; it is a cast.

The rules are declared once and shared by every surface that accepts the field, so the API and the form agree on what is valid. **[SCH-9]**

**SCH-11 — an id is declared once, by the entity that owns it.**

`organization_id` is declared in `organizationSchema` — `PrefixedIdSchema('org')`
(`turystack-modeling-pattern` › `TAB-20`) — and nowhere else: every
other schema, body, query or response that carries it references the owner's
field — `organizationSchema.shape.organization_id`. A route's path id is that
same field (`pathParameters: z.object({ order_id: orderSchema.shape.order_id })`),
so an id of another table is refused as `wrong_id_prefix` and a malformed one
as `invalid_id` before the use-case runs. Written in place, the same
id was `z.uuid()` in three schemas and `z.string()` in four, so the API
accepted in one route what it refused in the next. A field repeated across
contracts that is no id comes from where it is owned too: a six-digit code is
`OtpCodeSchema()` of `@turystack/fields` (`SCH-L5`), and the OAuth flow's `transaction_id`
and its answer, `nextActionResponseSchema` (`next_action`), come from `@turystack/nestjs-oauth/contract`. A list's filter on an id is not a declaration of it: `organization_id: IdsSchema()` inside `QuerySchema` is the query grammar's (`SCH-L3`), and stays. **[SCH-11]**

**SCH-12 — a file field declares its limits in the contract.**

A file field's schema declares every limit the server enforces on it, in the
contract the client is generated from: the largest size, the accepted MIME
types and the extensions each one may carry, the most files when the field
takes several, and — for an image — the constraints that apply, such as the
largest width and height. The declaration that validates the upload is the
one the document publishes, so the screen states the limits before the person
picks a file and refuses a wrong one before it travels, and the server and the
screen can never disagree on a number. A limit enforced but not published is
one the user learns by failing; a limit the screen hard-codes is a second
declaration that drifts from the first.

An upload that goes straight to storage holds the same law through its storage
context: the context's content types and size ceiling are declared once, at
registration, and the signed-upload route publishes them per context. The
domain field that later receives the stored key validates the key, not the
bytes. **[SCH-12]**

**SCH-10 — a validation failure carries a stable code, never a message to match on.**

Every failure exposes a machine-readable code that does not change with the validation library's version or locale. Callers branch on the code; the message is resolved from it. Matching on the text of an error is a contract nobody declared and everybody breaks. **[SCH-10]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| SCH-1 | Schema is the source of truth; downstream types derived by inference/projection, never hand-written — a bare `string`/`number`/`boolean` field in a `*.types.ts` whose name an entity schema already has is the hand-written copy | constitutional | `gate:derived-internal-type` · `manual` | Scenarios 1–2, 6 / ❌ |
| SCH-2 | Schemas and derived types in separate files, each with an exclusive responsibility; never mixed | constitutional | `gate:file-roles` | Scenarios 1–2 / ❌ |
| SCH-3 | Schema mirrors the table literally: every field (PK, FKs, business, timestamps, audit), each key the column's own `snake_case` name, closed-set values lowercase; the builder's `is_test` only when a rule reads it | constitutional | `gate:entity-id-prefix` | Scenario 1 / ❌ |
| SCH-4 | Every field carries inline metadata (description + example); terse descriptions | constitutional | `gate:schema-metadata` · `gate:contract-text` | Scenarios 1–2 / ❌ |
| SCH-5 | Enum/complex type extracted as a named schema before the main schema; never inline; every schema an entity's schema file exports carries the entity's name (`productServiceTypeSchema`, `ProductServiceType` — never `serviceTypeSchema`), a re-exported one the name of the entity that owns it; a weak entity's name is its whole name, context included (`notificationDeliveryChannelSchema`, `shippingLabelSequenceIdentitySchema`, `turystack-modeling-pattern` › `TAB-19`) | constitutional | `gate:entity-schema-prefix` · `manual` | Scenarios 1–2 / ❌ |
| SCH-8 | Field ordering: PK → FKs (+ Identity) → important → booleans → status → timestamps + audit | constitutional | `gate:model-field-order` | Scenario 1 |
| SCH-9 | An input field validates the ways its shape is wrong in practice, not only the shape | constitutional | `manual` | Scenario 3 / ❌ |
| SCH-10 | A failure carries a stable code; callers branch on the code, never on the message | constitutional | `manual` | Scenario 3 / ❌ |
| SCH-11 | An `*_id` is declared once, in its owner entity's schema; everywhere else it references that field (`organizationSchema.shape.organization_id`), never a `z.…` or a factory written in place; a list filter (`IdsSchema()` of query-dsl) is the query grammar's | constitutional | `gate:id-schema-owner` | Scenarios 1, 6 / ❌ |
| SCH-12 | A file field declares, in the contract the client generates from, every limit the server enforces — max size, accepted MIME types and extensions, max count when multiple, image constraints such as max dimensions — from the one declaration that validates it; a direct-to-storage upload publishes its context's limits through the signed-upload route | constitutional | `manual` | Scenario 3 / ❌ |
| SCH-L1 | Import from `zod`, never from `zod/v4` | stack lint | `biome:noRestrictedImports` | ❌ |
| SCH-L2 | Dates use `z.date()` (never `z.string()`); optional/nullable uses `.nullish()` | stack lint | `grit:no-string-date` | Scenario 1 / ❌ |
| SCH-L3 | Model schema is native Zod, no **local** wrappers; `z.infer` to derive types (never hand-write the shape); a list's query schema is `QuerySchema` from `@turystack/query-dsl` | stack lint | `grit:no-hand-written-model-type` · `grit:no-hand-rolled-list-query` | Scenarios 1–2, 5 / ❌ |
| SCH-L4 | Metadata via `.meta({ description, example })` chained directly on the field | stack lint | `gate:schema-metadata` | Scenarios 1–2 / ❌ |
| SCH-L5 | Input fields come from `@turystack/fields`; hand-rolled `.trim().min(1)`, `z.coerce.number()` on a body and hand-written document checks banned | stack lint | `grit:no-hand-rolled-field` | Scenario 3 / ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows in this section is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-CTR-1` | Contract declared once, types derive. | one Zod schema per concept — the entity in its domain, the DTO and response beside the controller, derived with `.pick`/`.extend` |
| `ARC-CTR-2` | Relationship imported from the owning module. | import the other domain's schema; never redeclare its fields |
| `ARC-CTR-3` | Module exposes an Identity to be referenced. | the domain exports its Identity type for others to reference |
| `ARC-CTR-7` | Contract data stays derived; never copied into local state. | types inferred from the schema, never a parallel hand-written interface |
| `ARC-CTR-8` | One list grammar at every edge. | the query schema is `QuerySchema` over query-dsl schemas; the same declaration reaches the SDK and the codec |
| `ARC-CTR-9` | The contract is the entity schemas and the routes beside their controllers. | the domain holds its entity schemas, each `{resource}.controller.contract.ts` its routes, `apps/api/src/contract/contract.ts` assembles them; a frontend consumes the SDK |
| `ARC-CTR-10` | A response picks, it never omits. | `orderSchema.pick({...})`; `.omit(` in the contract fails `gate:contract-response-pick` |

`ARC-CTR-1` kills the second **shape** — the hand-rewritten type. `ARC-CTR-7`
kills the second **copy** — the instance field that stores the result of a read
and goes stale in silence. `typecheck` catches the first; it catches nothing of
the second.


---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack · Zod)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **The examples are written as the code is** (`PRJ-13`): no law id and no explaining comment inside a ✅ block — the prose around it explains. A ❌ block names the id it violates as its label.

**Mechanisms per rule (NestJS · @turystack):**

- **SCH-1** — `z.infer<typeof xxxSchema>` derives the type; `Pick`/`Omit`/`Partial` project it for downstream inputs (see `04-use-cases`, `05-repositories`).
- **SCH-2** — `domains/{domain}/src/entities/{entity}/{entity}.schema.ts` (every aggregate in its folder, the only one of a domain included, `PRJ-4`) uses `export const xxxSchema = z.object(...)` + enums/Identity; `apps/api/src/controllers/{audience}/{domain}/{resource}/{resource}.controller.contract.ts` — beside its controller (`CTL-12`) — declares bodies, queries, responses and routes; the domain's `{entity}.types.ts` uses `import type { z } from 'zod'` + `export type Xxx = z.infer<typeof xxxSchema>`.
- **SCH-3** — the domain's entity schema mirrors, key for key, the table defined in `packages/database/src/schema/{domain}.ts` (`defineDatabaseSchema` from `@turystack/nestjs-database`), and every key is the column's name verbatim — `product_id`, `category_id`, `created_at`, `deleted_at` — so the two files can be read side by side without translating anything: PK (`PrefixedIdSchema('prd')` over `schema.id('prd')`), FKs (`PrefixedIdSchema('cat')` over `schema.idRef('cat')`, the prefix of the table pointed at — taken from its owner's schema, `SCH-11`), timestamps (`z.date()`), `deleted_at` (`z.date().nullish()`). Distinct roles, same model **and the same spelling**: the Zod schema validates the business shape; the database schema defines persistence (see `05-repositories`).
- **SCH-4** — `.meta({ description: '...', example: '...' })` on every field; description without "Timestamp when", "of the user", "in the global catalogue".
- **SCH-5** — `export const xxxStatusSchema = z.enum(XXX_STATUSES).meta(...)` before `xxxSchema`; every enum and relationship sub-schema defined before the main one. A closed set stored in a `text` column has its values declared once, in `packages/database/src/schema/{domain}.enums.ts` (`export const PRODUCT_STATUSES = ['active', 'inactive', 'draft'] as const`): the column is `schema.text({ enum: PRODUCT_STATUSES })` — still `text`, no migration (`turystack-modeling-pattern` › `TAB-4`) — and the entity schema builds its enum from the same list, `z.enum(PRODUCT_STATUSES)`, so the row the repository returns and the schema's type agree without a cast. The strings in the list are the values the column holds, lowercase `snake_case` (`SCH-3`) — `'active'`, `'sign_in'` — and the `example` in `.meta(...)` is one of them, spelled the same way. The enum carries its name, `id: 'ProductStatus'`, and the response a route answers for the entity carries the entity's, `.meta({ id: 'Product' })`: the document publishes each once, as the component a generated client names (`turystack-modeling-pattern` › `TAB-16`). Every schema the file exports starts with the entity's camelCase name — the folder `entities/user-social-identity/` exports `userSocialIdentitySchema`, `userSocialIdentityProviderSchema`, `userSocialIdentityEventDataSchema` — and the `id` and the inferred type follow it (`id: 'UserSocialIdentityProvider'`, `type UserSocialIdentityProvider`); a set another entity owns is imported from that entity's file under that entity's name, never re-declared or re-exported bare (`gate:entity-schema-prefix`).
- **ARC-CTR-2** — `import { categoryIdentitySchema } from '../category/category.schema'` inside the domain, or `from '@acme/catalog'` from another domain; never `z.object({ category_id: z.string(), name: z.string() })` inline.
- **ARC-CTR-3** — `export const xxxIdentitySchema = xxxSchema.pick({ xxx_id: true, name: true })` in the same `*.schema.ts`; `export type XxxIdentity = z.infer<typeof xxxIdentitySchema>` in `*.types.ts`.
- **SCH-8** — the field order in `z.object(...)` mirrors the convention: PK → FKs + Identity → important → booleans → status → timestamps.
- **SCH-L1** — the project uses Zod v4; the canonical import is `import { z } from 'zod'` — never `import { z } from 'zod/v4'`.
- **SCH-L2** — `z.date()` for `created_at`/`updated_at`/`deleted_at`; `.nullish()` for optional/nullable fields. A nullable field reaches the published OpenAPI 3.1 document as a type list (`{ type: ['string', 'null'] }`) or an `anyOf` with a `null` branch, never 3.0's `nullable: true` (`03-controllers.md` › *Transport contracts*).
- **SCH-L3** — in the **model** schema use `z.object`, `z.string`, `z.boolean`, `z.array`, `z.enum` directly; never a wrapper invented in the domain file. A stack package is not a wrapper: `@turystack/fields` on input fields (`SCH-L5`) and on every key — `PrefixedIdSchema('<prefix>')`, never `z.uuid()` or `z.string()` (`turystack-modeling-pattern` › `TAB-20`) — and `@turystack/query-dsl` on query parameters are the exceptions, and each is mandatory where it applies. A list endpoint's query is `QuerySchema({ ... })`: one key per filter (`ListSchema`, `RangeSchema`, `MoneyRangeSchema`, `DateRangeSchema` + `TimezoneSchema`, `IdsSchema`, `TagsSchema`, `BooleanSchema`), plus `search: SearchSchema(...)`, `sort: SortSchema(...)` and `pagination: PaginationSchema(...)` — `CursorPaginationSchema(...)` when the first page is cursor-based (DynamoDB). OpenAPI shows each flat param; the parse nests `search`, `sort` and `pagination` so the use-case passes them to `findPage` untouched (`REP-L1`, `ARC-CTR-8`). Every `kind: 'list'` route declares `sort: SortSchema([...])` with the fields a person would order by — name, e-mail, dates, status, columns of the table `findPage` reads — and a default: that allow-list is exactly the set of sortable headers of the table that shows the list (`turystack-frontend-pattern` › `TBL-12`); `gate:table-sort` fails a list route without it.
- **SCH-L4** — `.meta(...)` chained directly on the field's schema (never in a comment nor in separate docs).
- **SCH-9** — the input schema (`{resource}.controller.contract.ts` beside the controller, `CTL-L2`) builds its user-facing fields with `@turystack/fields`: `RequiredStringSchema`, `EmailSchema`, `MoneySchema`, `DateOnlySchema`, `FileSchema`, `UrlSchema`, and `@turystack/fields/br` for `CpfSchema`/`CnpjSchema`/`PhoneSchema`. The model schema (Scenario 1) keeps native Zod — it mirrors the table, not a keyboard — except its keys, which are `PrefixedIdSchema` like the table's `schema.id`/`schema.idRef`.
- **SCH-12** — a multipart file field is `FileSchema({ maxSize, accept })` or `ImageSchema({ maxSize })` of `@turystack/fields`, the limits passed as options and never left to the defaults a reader cannot see; the extensions follow from each accepted MIME type, and `strictExtension` refuses a name that contradicts its type. Several files are `RequiredArraySchema(FileSchema({ … }), { max })`, the count bounded there. An image's dimensions are options of the image field, declared beside its size; a direct upload's are its context's `imageBounds`, with the same numbers (`STG-8`). The same options are what the field publishes in the document, so the SDK carries them to the form. A direct upload goes through the `sign-upload` route of `@turystack/nestjs-storage`, whose body is one variant per context with that context's `content_type` enum and `size_bytes` ceiling; the domain's write takes the temp key (`resolvePublicUpload`/`resolvePrivateUpload`), never the limits again.
- **SCH-10** — every failure carries `params.code` from `FieldIssueCode`, a lowercase snake_case code (`invalid_email`; `turystack-modeling-pattern` › `TAB-10`) that reaches the client as `errors[].code`; `formatErrors(error, resolve)` flattens a `ZodError` into `Record<path, { code, message, params }>`. A missing value always resolves to `required`, never to `invalid_type`.
- **SCH-L5** — `import { RequiredStringSchema } from '@turystack/fields'`; never `z.string().trim().min(1)`, `z.coerce.number()` on a body field, `Math.round(value * 100)` for money, `z.coerce.date()` for a calendar date, or a hand-written CPF/CNPJ regex. Every one of those has a schema that already covers the case the hand-rolled version misses.

### ✅ How to do it

**Scenario 1 — main schema: extracted enum, Identity, FK join, full coverage, field ordering:** `[SCH-1, SCH-2, SCH-3, SCH-4, SCH-5, ARC-CTR-2, ARC-CTR-3, SCH-8, SCH-11, SCH-L1, SCH-L2, SCH-L3, SCH-L4]`

```typescript
// packages/database/src/schema/catalog.enums.ts
export const PRODUCT_STATUSES = ['active', 'inactive', 'draft'] as const
```

```typescript
// domains/catalog/src/entities/product/product.schema.ts
import { z } from 'zod'

import { PrefixedIdSchema } from '@turystack/fields'

import { PRODUCT_STATUSES } from '@acme/database'

import { categoryIdentitySchema } from '../category/category.schema'

import { productPriceSchema } from './product-price.schema'

export const productStatusSchema = z
  .enum(PRODUCT_STATUSES)
  .meta({ description: 'Product status', example: 'active', id: 'ProductStatus' })

export const productSchema = z.object({
  product_id: PrefixedIdSchema('prd').meta({ description: 'Product id', example: 'prd_00VU3Jnbkut1Oveira22bOIu' }),
  category_id: categoryIdentitySchema.shape.category_id.meta({ description: 'Category id' }),
  category: categoryIdentitySchema,
  name: z.string().meta({ description: 'Product name', example: 'Headphones' }),
  prices: z.array(productPriceSchema),
  description: z.string().nullish().meta({ description: 'Product description' }),
  is_gift: z.boolean().meta({ description: 'Sold as gift', example: false }),
  status: productStatusSchema,
  created_at: z.date().meta({ description: 'Creation timestamp' }),
  updated_at: z.date().meta({ description: 'Last update timestamp' }),
  deleted_at: z.date().nullish().meta({ description: 'Deletion timestamp' }),
})

export const productIdentitySchema = productSchema.pick({
  product_id: true,
  name: true,
})
```

Read top to bottom: the status values live once in the database package, and
the enum is extracted as a named schema before the main one (`SCH-5`). The main
schema covers every field in `SCH-8`'s order (`SCH-3`). `category_id`
references the owner's id (`SCH-11`); `category` is the imported Identity,
never inline nor the full entity (`ARC-CTR-2`, `ARC-CTR-3`); `prices`, the main
1:N join, is the full schema imported. Optional is `.nullish()`, a date
`z.date()` (`SCH-L2`). `productIdentitySchema` is the domain's own Identity,
what another entity holds when it points at a product (`ARC-CTR-3`). The row
carries `is_test` too, from the schema builder (`turystack-modeling-pattern` ›
`TAB-17`); the entity schema does not declare it, because no route reads or
writes it.

**Scenario 2 — types file: only derived types, never hand-written:** `[SCH-1, SCH-2, SCH-L3]`

```typescript
// domains/catalog/src/entities/product/product.types.ts
import type {
  productIdentitySchema,
  productSchema,
  productStatusSchema,
} from './product.schema'
import type { z } from 'zod'

export type Product = z.infer<typeof productSchema>
export type ProductStatus = z.infer<typeof productStatusSchema>
export type ProductIdentity = z.infer<typeof productIdentitySchema>
```

**Scenario 3 — input schema: the model schema says what a product *is*, this says what a human is allowed to type:** `[SCH-9, SCH-10, SCH-12, SCH-L5, SCH-4, CTL-L2]`

```typescript
// apps/api/src/controllers/console/catalog/product/product.controller.contract.ts
import {
  DateOnlySchema,
  FileSchema,
  ImageSchema,
  MoneySchema,
  OptionalStringSchema,
  RequiredArraySchema,
  RequiredStringSchema,
  UrlSchema,
} from '@turystack/fields'
import { CnpjSchema } from '@turystack/fields/br'
import { z } from 'zod'

import { productSchema, productStatusSchema } from '@acme/catalog'

export const createProductBody = z
  .object({
    name: RequiredStringSchema({ min: 3, max: 120 }),
    description: OptionalStringSchema({ max: 2000 }),
    price_cents: MoneySchema({ minCents: 1 }),
    available_on: DateOnlySchema({ notPast: true }),
    supplier_document: CnpjSchema(),
    manual_url: UrlSchema({ blockPrivateHosts: true, requireHttps: true }),
    manual_file: FileSchema({ accept: ['application/pdf'], maxSize: 10 * 1024 * 1024 }),
    photos: RequiredArraySchema(ImageSchema({ maxSize: 2 * 1024 * 1024 }), { max: 5 }),
    category_ids: RequiredArraySchema(productSchema.shape.category_id),
    status: productStatusSchema,
  })
  .strict()

export const productResponse = productSchema
  .pick({
    product_id: true,
    name: true,
    status: true,
    created_at: true,
  })
  .meta({ id: 'Product' })
```

`'   '` fails `name` as `required`, not as `too_small`: the value is sanitized
before the bounds are measured. The price is assembled in minor units from the
digit string, never rounded through a float, at its currency's ISO 4217
scale; every other money operation — a percentage or fee (`percentOf`,
`basisPointsOf`, with an explicit rounding mode), a split (`allocate`), a
change of scale (`toMinor`, `fromMinor`), a display (`formatMoney`) — comes from `@turystack/units`, never
`Math.round(amount * 100)` (`PRJ-12`); a calendar date stays a calendar
date, where `z.coerce.date()` would make it an instant and move the day in a
negative-offset zone (`SCH-L5`). The file's limits are the declaration —
validated here, published to the form (`SCH-12`). Every field that leaves was
chosen, so the next column added to the product stays in until someone picks
it (`ARC-CTR-10`), and the response carries the name a client calls it
(`turystack-modeling-pattern` › `TAB-16`).

**Scenario 4 — the failure crosses the wire as a code:** `[SCH-10]`

```typescript
import { formatErrors } from '@turystack/fields'
import type { FieldIssueCode } from '@turystack/fields'

const messages: Record<FieldIssueCode, string> = { /* ... */ }

const result = createProductBody.safeParse(input)

if (!result.success) {
  const errors = formatErrors(result.error, (issue) => messages[issue.code])
}
```

`messages` is exhaustive by construction: a new code with no message is a
compile error here, not a blank string in production (`SCH-10`). `errors` reads
`{ name: { code: 'required', message: 'Campo obrigatório', params: {}, path: 'name' } }`.

**Scenario 5 — list query schema: one declaration, from the URL to `findPage`:** `[SCH-L3, REP-L1, ARC-CTR-8, CTL-L2, CTL-13]`

```typescript
// apps/api/src/controllers/console/sales/order/order.controller.contract.ts
import {
  DateRangeSchema,
  ListSchema,
  MoneyRangeSchema,
  PaginationSchema,
  QuerySchema,
  SearchSchema,
  SortSchema,
  TimezoneSchema,
} from '@turystack/query-dsl'

export const orderFilterShape = {
  status: ListSchema(['pending', 'paid', 'cancelled']),
  amount: MoneyRangeSchema,
  created_at: DateRangeSchema,
  tz: TimezoneSchema,
  search: SearchSchema({ fields: ['number', 'customer_email'] }),
}

export const listOrdersQueryShape = {
  ...orderFilterShape,
  sort: SortSchema(['created_at', 'amount'], {
    default: [{ direction: 'desc', field: 'created_at' }],
  }),
  pagination: PaginationSchema({ maxLimit: 50 }),
}

export const listOrdersQuerySchema = QuerySchema(listOrdersQueryShape)
```

```typescript
// apps/api/src/controllers/console/sales/order/order.controller.ts
import { createRequestSchema } from '@turystack/nestjs-server'

import { listOrdersQuerySchema } from './order.controller.contract'

const listOrdersRequest = createRequestSchema({ query: listOrdersQuerySchema })
```

The contract declares the query the boundary accepts (`PRJ-6`) — a URL such as
`?status=!cancelled&amount=>=1000&created_at=>=now-30d&tz=America/Sao_Paulo&sort=-created_at&page=2`.
The filters are declared once, so the list and its counts read take the same
keys (`CTL-13`), and the controller's transport wraps the schema, never restates
it (`CTL-L2`). The keys are the API's names, not the columns': `amount` is what the client
filters, `total_cents` is where it lives, and the use-case maps one to the other
(`04-use-cases.md` › *Lists*). Scope is never a key here (`ARC-SEC-1`).

**Scenario 6 — internal types and repeated ids: derived from their owner:** `[SCH-1, SCH-11]`

```typescript
// domains/iam/src/support/iam.seed.types.ts
import type { CONTENT_LOCALES } from '@acme/database'

import type { PermissionKey } from '@/entities/permission/index.js'
import type { Role, ShippedRoleKey } from '@/entities/role/index.js'

export type IamSeedText = Readonly<Record<(typeof CONTENT_LOCALES)[number], string>>

export type RoleSeed = Pick<Role, 'kind'> & {
  description: IamSeedText // an i18n field: written in every content locale
  key: ShippedRoleKey
  name: IamSeedText
  permissions: PermissionKey[]
}

// apps/api/src/controllers/console/iam/member/member.controller.contract.ts
export const updateMemberBody = z.object({
  role_id: roleSchema.shape.role_id,
})
```

The gate reads the first half by name: a bare `string`, `number` or `boolean`
in a `*.types.ts` whose name a contract entity schema also declares is a
finding (`gate:derived-internal-type`). A field the entity does not have —
`permissions` above — is judged by review, which is why `SCH-1` stays `manual`
too.

### ❌ Never do

```typescript
// ❌ [SCH-L1] importing from zod/v4
import { z } from 'zod/v4'

// ❌ [SCH-4] field without .meta / verbose description
name: z.string()
created_at: z.date().meta({ description: 'Timestamp when the product was created' })

// ❌ [SCH-L2] date as a string
created_at: z.string()

// ❌ [SCH-5] inline enum instead of an extracted named schema
status: z.enum(['active', 'inactive'])

// ❌ [SCH-5] a closed set or sub-schema without its entity's name — in product.schema.ts
export const serviceTypeSchema = z.enum(SERVICE_TYPES).meta({ id: 'ServiceType' })
export const audienceSchema = z.enum(AUDIENCES)        // in permission.schema.ts
export const createWorkspaceSchema = z.object({ … })   // in workspace.schema.ts
// ✅ productServiceTypeSchema / id 'ProductServiceType', permissionAudienceSchema, workspaceInputSchema

// ❌ [SCH-5] a weak entity's set named after the short name — in notification-delivery.schema.ts
export const deliveryChannelSchema = z.enum(NOTIFICATION_DELIVERY_CHANNELS).meta({ id: 'DeliveryChannel' })
// ✅ notificationDeliveryChannelSchema / id 'NotificationDeliveryChannel' (turystack-modeling-pattern › TAB-19)

// ❌ [turystack-modeling-pattern › TAB-16] an extracted enum with no name — the document
// writes it again at every use, and each client names each copy after its place
export const productStatusSchema = z.enum(['active', 'inactive']).meta({ description: 'Product status' })

// ❌ [ARC-CTR-2] duplicating the related schema instead of importing it
category: z.object({ category_id: z.string(), name: z.string() })

// ❌ [ARC-CTR-3] FK join with the full entity instead of the Identity (heavy/recursive join)
category: categorySchema  // use categoryIdentitySchema

// ❌ [SCH-1] hand-written type instead of derived from the schema
export type Product = { product_id: string; name: string }
export type RoleSeed = { key: string; name: string; kind: 'environment' | 'organization' | 'platform' }

// ❌ [SCH-11] the owner's id written again — PrefixedIdSchema('rol') here, z.string() in the next contract
export const updateMemberBody = z.object({ role_id: PrefixedIdSchema('rol') })
// ✅ z.object({ role_id: roleSchema.shape.role_id })

// ❌ [turystack-modeling-pattern › TAB-20] a key typed as any UUID — another table's id passes, and the key is no longer the table's
product_id: z.uuid().meta({ description: 'Product id' })

// ❌ [SCH-2] schema and type in the same file

// ❌ [PRJ-6] a schema in an operation — a second declaration the mock and the
// frontend never see; the request belongs beside its controller, in its
// .controller.contract.ts, and the use-case takes an internal type
// domains/order/src/use-cases/cancel-order/cancel-order.schema.ts

// ❌ [ARC-CTR-10] a response built by removal — the next column goes out by default
export const productResponse = productSchema.omit({ cost_cents: true })

// ❌ [SCH-L3] custom wrapper instead of native Zod
const myString = (desc: string) => z.string().meta({ description: desc })
field: myString('Product name')  // use z.string().meta({ description: 'Product name' })

// ❌ [SCH-L5] hand-rolled input validation — every line here has a case it misses
name: z.string().min(1).trim()          // '   ' passes — .trim() runs after the bound
name: z.string().trim().min(1)          // right order, wrong code: reports `too_small`,
                                        // and a zero-width space passes either way
                                        // use RequiredStringSchema()
price_cents: z.coerce.number()          // '' becomes 0 — a blank field is not a zero
                                        // use MoneySchema()
available_on: z.coerce.date()           // '2026-01-01' is 31 December in São Paulo
                                        // use DateOnlySchema()
document: z.string().regex(/^\d{11}$/)  // 111.111.111-11 matches and is invalid
                                        // use CpfSchema()
manual_url: z.url()                     // accepts javascript: and http://169.254.169.254
                                        // use UrlSchema({ blockPrivateHosts: true })

// ❌ [SCH-12] a file field whose limits the contract never states — the person learns
// the ceiling by failing, and the form hard-codes '10 MB' beside a server that says 5
invoice: z.instanceof(File)                                    // checks nothing, publishes nothing
invoice: FileSchema()                                          // the 5 MiB default, any type, unseen
if (file.size > 10 * 1024 * 1024) { throw … }                  // a limit in the use-case, not in the contract
// use FileSchema({ accept: ['application/pdf'], maxSize: 10 * 1024 * 1024 })

// ❌ [SCH-10] branching on the message text instead of the code
if (issue.message.includes('Too small')) { /* breaks on the next zod release */ }

// ❌ [SCH-L3, REP-L1] a list's query rebuilt by hand — the SDK, the codec and
// findPage each meet a grammar nobody declared
query: z.object({
  page: z.coerce.number().int().min(1).default(1),   // '' becomes page 0; '1e1' is page 10
  sort_by: z.enum(['created_at', 'total_cents']),    // no tie-breaker, no default
  order: z.enum(['asc', 'desc']),
})
// use QuerySchema({ sort: SortSchema([...]), pagination: PaginationSchema() })

// ❌ [SCH-L4] metadata in a comment or a separate object instead of .meta() chained on the field
/** @description Product name */
name: z.string()
```

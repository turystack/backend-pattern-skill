# Project Structure & Domain Boundaries

**Concept.** The structure reflects business capabilities and delivery points.
Folders exist when they hold real code; the CLI does not create empty zones.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code and the tree in
> TypeScript · NestJS · @turystack. The split, `XXX-n` versus `XXX-Ln`, and
> why an `ARC-…` law is cited and never restated: `turystack-backend-pattern`
> › *How a section is written*.

---

**Rules defined here:** `PRJ-1` · `PRJ-2` · `PRJ-3` · `PRJ-4` · `PRJ-5` ·
`PRJ-6` · `PRJ-7` · `PRJ-8` · `PRJ-9` · `PRJ-10` · `PRJ-11` · `PRJ-12` ·
`PRJ-13` · `PRJ-14` · `PRJ-15` · `PRJ-16` · `PRJ-17` · `PRJ-18` · `PRJ-19` ·
`PRJ-20` · `PRJ-21` · `PRJ-22` · `PRJ-23` · `PRJ-24` · `PRJ-L1` — the law is the *Invariants* table below;
every ❌ item cites the id it violates.

## 🌐 Generic pattern (portable — stack-independent)

**PRJ-1 — the domain's internal dependency order.**

Inside a domain the order is schema → entity → persistence → operation →
composition → delivery: the entity's schema, then entity,
then the table registration, then use-case, then orchestrator, then
controller/handler. It is `ARC-LAY-1` at the granularity of one domain folder,
and it is what makes the domain testable with no infrastructure. **[PRJ-1]**

**PRJ-2 — a shared capability is registered once, at the consuming app's root.**

A module the whole app depends on — database, logger, IAM, cache — is registered
at the root of the app that consumes it, never re-registered per domain and
never wrapped in a local module that only re-exports it. In an API that place is
the library's file in `modules/platform/`, where its configuration is written
(`PRJ-23`). A second registration means a second instance, a second connection
pool and a configuration that drifts. **[PRJ-2]**

**PRJ-3 — a shared artifact never lives inside a delivery app.**

Schema, migration, entity and use-case belong to a shared package. An app
folder holds its delivery point, its own configuration and nothing another app
would need. The moment a second app needs the artifact, an app-owned copy is a
fork. **[PRJ-3]**

**PRJ-4 — every aggregate owns its own files, and no file covers them all.**

Every aggregate has its own folder under `entities/`, the first one included: a
domain with one aggregate is a domain with one folder there, and the second
aggregate is a second folder beside it — nothing moves when it arrives. There
is no types file for the whole domain: a file every folder imports from is a
file every folder is coupled to, and the type an operation needs stops being
findable from the operation that needs it. A row is inferred where it is used
rather than published beside the entity under a second name — the entity
already holds that name, and two names for one shape is the pair that drifts.
One aggregate is one `.entity.ts`; the one other class it may hold is a child
entity, which has no table (`06-entities.md` › `ENT-12`). With a table, it is an
entity of its own, in its own folder.
The folder's name is the entity's name. Whether an entity is a strong aggregate
or a weak entity is decided once, in `turystack-modeling-pattern` › `TAB-19`. A
strong aggregate keeps the short name, without its domain: `Product`,
`Subscription`, `Invoice`, `Shipment`. A weak entity — one that exists only
inside the context of its owner, an aggregate or the domain — carries that
context in its name everywhere the code names it: the entity folder, the class,
the schema, the types, the mock and the constants
(`entities/shipping-label-sequence/`, `ShippingLabelSequence`,
`shippingLabelSequenceSchema`, `ShippingLabelSequencePrefix`,
`mockShippingLabelSequence`, `SHIPPING_LABEL_SEQUENCE_NUMBER_DIGITS`; likewise
`UserSocialIdentity`, `NotificationPreference`, `ProductPrice`,
`StoreLocation`, `CustomerAddress`). The same name reaches the contract and the
bus: its closed sets (`SCH-5`), its controller folder (`CTL-10`), its route
resource (`CTL-7`), its `operationId`s and exports (`CTL-15`) and its events
(`EVT-1`), and the model: its table, its key and every foreign key to it
(`shipping_label_sequence`, `shipping_label_sequence_id`;
`billing_catalog_product_price`, `product_price_id` —
`turystack-modeling-pattern` › `TAB-2`). A permission key keeps the catalogue's
— renaming code never renames a role's grant, and a table still on an older
name moves by a migration of renames, never by the code alone. A bare
`LabelSequence` or `Preference` reads as a concept of its own and collides with
the next domain's word; the prefix says whose it is. Every place, file by file,
is *A weak entity, end to end* below. **[PRJ-4]**

**PRJ-5 — an operation is a folder inside its context, and its input is an internal type.**

One operation, one folder, filed under the context it belongs to:
`use-cases/{context}/{operation}/` and `orchestrators/{context}/{operation}/`.
A context is one aggregate of the domain — `organization`, `membership`,
`otp`, `session` — named as its folder under `entities/`. A flat
`use-cases/` with fifty-five operations is a list nobody can scan; filed by
context, the operations that touch the same table sit together, and the one a
new need should reuse is found by opening one folder. The operation's folder
holds the operation — `<operation>.use-case.ts` or `<operation>.orchestrator.ts`,
named by the verb table (`04-use-cases.md` › `UC-13`) — its internal types and
a barrel. The barrel is what the
domain's own index imports, so adding a file to an operation never changes the
line that exports it. An operation validates nothing and declares no schema:
what the boundary accepts was validated at the boundary, and what reaches the
operation is a type. **[PRJ-5]**

**PRJ-6 — only the edges have schemas.**

There are two edges, and both are written in the Design
(`turystack-architecture-pattern` › `ARC-CTR-9`). The entity's schema is one of
its aggregate's files, in its domain. A route's request and response, picked
from the entity, live in the `{resource}.controller.contract.ts` beside the
controller that serves it, with the route and its mocks. Any other schema in a
domain is a second declaration the mock and the frontend never see, so it
drifts from the contract with nothing to catch it. The API depends on the
domains and never the reverse: a domain imports nothing from the API.
**[PRJ-6]**

**PRJ-7 — a condition never waits for a call.**

An awaited call a condition depends on is extracted into a named constant
first — Fowler's *Extract Variable* (*Introduce Explaining Variable*). It holds
for any condition: `if`, `while`, a ternary's test.
A query or a request hidden inside the parentheses is a step the debugger
cannot stop between and the review cannot name. A question its method already
names (`user.isActive()`, `seats.has(id)`) reads in place. **[PRJ-7]**

```typescript
// ✅
const codeValid = await this.otpService.verifyCode(input.code)

if (!codeValid) {
  throw new iamExceptions.invalidCode()
}

if (!user.isActive()) {
  throw new iamExceptions.inactiveUser({ resource_id: user.user_id })
}
```

**PRJ-8 — a name is never abbreviated.**

A name is the whole word its context calls the thing — variable, parameter,
function, type, file, folder. An injected dependency is its type's name in
lower camel case: `private readonly userRepository: Repository<'user'>`,
`private readonly clockService: ClockService`, `private readonly otpService:
OtpService`; its mock keeps the name (`let userRepository:
Mocked<Repository<'user'>>`). An abbreviation saves the writer one second and
costs every reader a lookup, and two people abbreviate the same word two ways.
The gate refuses these declared names: `tx` `ctx` `req` `res` `msg` `cfg`
`conf` `err` `e` `i` `j` `k` `idx` `opts` `val` `obj` `arr` `str` `num` `fn`
`cb` `el` `evt` `ev` `btn` `usr` `pwd` `repo` `svc` `mgr` `tmp`. A library's
own idiom stays (`t` of i18n, `z` of zod, `_` for a discarded value); `db` is
decided case by case. **[PRJ-8]**

This replaces the earlier rule "the field is the table's name"
(`private readonly order: Repository<'order'>`): the field is now the type's
full name, `orderRepository`.

**PRJ-9 — configuration lives at the package root.**

A config file — `*.config.*`, `*.setup.*`, `*.global.*` — sits beside the
`package.json` it configures: `vitest.config.ts`, `vitest.setup.ts`,
`vitest.e2e.config.ts`, `vitest.smoke.config.ts`, `vitest.e2e.full.config.ts`,
`vitest.e2e.local.ts` (the local target's setup). There is
no `src/test/` folder; a domain's test helpers live in `src/support/test/`,
and the API's E2E suite and its helpers live outside `src`, in `e2e/` and
`e2e/support/` (`TST-18`).
A config buried in `src/` is found only by reading the config that points at
it, and `src/test/` is a parallel tree where a moved file leaves its helper
behind. The exception is an Android module: `src/test/` and `src/androidTest/`
beside its `build.gradle.kts` are Gradle's own test folders. **[PRJ-9]**

**PRJ-10 — human text writes the project's name in Title Case.**

The slug (`acme`) is an identifier: `@acme/iam`, `acme.localhost`, the
database name, a test e-mail. Text a person reads — a health message, an API's
title, a description — writes the name (`'Acme is healthy'`). The product a
person uses is named by its brand (`ARC-TOP-11`), not by the project.
A lowercase slug in a sentence reads as a typo in front of the customer.
**[PRJ-10]**

**PRJ-11 — `support/` holds only what is transversal.**

A domain's `support/` holds what no aggregate owns and every operation may
lean on: its exceptions, its providers, its seed and its primitives
(`support/crypto/`, the hash both the password and the code
use; the seed's own data and types, `PRJ-18`). It runs no operation either: a
use-case, an orchestrator, a flow or a step called from `support/` is
composition with no name, and it hides from whoever reads the operations. A port is not support: it is the domain's `src/ports/`, and
its adapter the domain's `src/adapters/` (`ADP-L1`). Nothing in it takes or injects a `Repository`: a function that receives
one is an operation without a name — `issueCode(otpRepository, …)` hid a
use-case, `revokeSessions(sessionRepository, …)` another — and it escapes the
one-context rule (`UC-8`) and the reuse list (`ARC-LAY-10`) at once. A rule
over one aggregate's state goes to that entity (`isWithin` is
`Membership`'s, the slug retry is `Organization`'s); a read or a write goes to
a use-case of its context. The seed is the one exception: `iam.seed.ts` is the bootstrap that brings the database in line with the catalogue, and it writes through the repositories. **[PRJ-11]**

**PRJ-12 — a domain constant lives in its entity's `.constants.ts`.**

Every constant of a domain — a limit, a lifetime, a reserved key, a catalogue —
is declared in `entities/{entity}/{entity}.constants.ts` of the entity whose
rule reads it: `otp.constants.ts` holds `MAX_OTP_ATTEMPTS`, `OTP_CODE_LENGTH`
and the issue limits per purpose, `organization.constants.ts` the slug attempts
and `PLATFORM_ORGANIZATION_SLUG`, `role.constants.ts` `FOUNDER_ROLE_KEY`,
`permission.constants.ts` the permission catalogue. An `export const
UPPER_CASE` anywhere else is a value someone will declare a second time,
because nobody knew where the first one was. Two constants live elsewhere,
both of an integration rather than of an entity: a port's token is half of
the port, declared with its interface in `ports/{name}/{name}.port.ts`, and an
adapter module's own tokens (its options, a provider client) sit in
`adapters/{name}/{name}.constants.ts` (`ADP-L1`). A closed set of a column is not a
constant of the domain: its values live in `packages/database`
(`turystack-modeling-pattern` › `TAB-4`). A constant's *unit math* is not
written by hand either: a lifetime is `minutes(15)` or `days(7)`, a cache or
lock TTL in seconds is `toWholeSeconds(minutes(5))`, a size limit
`megabytes(10)` or `mebibytes(10)`, a distance `EARTH_RADIUS_KM` — all from
`@turystack/units` (`MILLISECONDS_PER_*` for what no helper covers), never
`86_400_000`, `60 * 60 * 1000`, `6371` or
`5 * 1024 * 1024`, where seconds and milliseconds, SI and binary, silently
mix. "Tomorrow at the same time" is `addDaysInZone`, not `+ days(1)`: a
calendar day across daylight saving is 23 or 25 hours. A seed's rows are not
constants of an entity: they live in `support/<domain>.seed.data.ts`
(`PRJ-18`). **[PRJ-12]**

**PRJ-13 — a comment documents reusable code, and never cites a law.**

A doc comment belongs where a caller needs context to use the code: a library,
a `packages/*` export, a transversal `support/` function. A controller, a
use-case, an orchestrator and an entity carry none — their name, their types
and their test say what they do; at most one line says *why*, when the reason
is not in the code. No comment anywhere names a law id (`UC-8`, `ARC-SEC-1`):
the id is the review's vocabulary, it moves when the skill does, and in code it
reads as an instruction the next reader cannot check. The examples in this
skill follow the same rule. **[PRJ-13]**

**PRJ-14 — a blank line separates sections.**

A method, an accessor and the constructor each have a blank line before and
after them: a method's decorator never sits on the line after the
constructor's `) {}`, and two methods never touch. Consecutive fields may stay
together, grouped as `ENT-5` orders them; the last field and the next member
have a blank line between them. Import groups — packages, the project's
packages, relative paths — are separated by one blank line. A decorator glued
to the previous member reads as part of it. **[PRJ-14]**

**PRJ-15 — each domain declares its own notifications: its topics, the templates they go out with, and its calculated alerts; each e-mail a JSX file of its own.**

A domain that notifies holds `src/notifications/`, and everything it sends is
there: its topics (`<name>.topic.ts`, `defineTopic`), listed by
`<domain>.topics.ts` for the apps' `NotificationsModule.forRoot({ topics })`,
and, beside them, one folder per channel with the templates those topics use —
`notifications/emails/<name>.email.tsx` (`defineEmail`), each with its render
test `<name>.email.test.tsx`, and `notifications/whatsapp/<name>.whatsapp.ts`
(`defineWhatsApp`, `defineWhatsAppAuthentication`), each with its test
`<name>.whatsapp.test.ts`. A channel folder holds nothing else — no list, no
barrel, no subfolder: the topic imports its templates, and the topics list is
the only list. An e-mail's `render` returns JSX —
`<p>{t('iam.emails.code.body', { code })}</p>` — the way the message reads.
The use-case imports the topic only and sends it
(`notificationService.send(topic, …)`, `EVT-11`) — never a template itself.
There is no shared templates package: a message belongs to the domain that
holds the fact it tells, and the brand layout (`EVT-14`) is the lib's, set once
per app. A domain never imports another domain's topics or templates — a
domain that has something to say declares its own topic.

The domain's **alerts** sit there too, in `notifications/alerts/`: one
`<name>.alert.ts` per alert kind (`defineNotificationAlert({ id, category,
audience, level, variables, permission?, action? })`, `level` `critical` ·
`warning` · `info` — no query), and `<domain>.alerts.ts`, the domain's
**one source** (`defineNotificationAlertSource({ alerts, query })`) for
`NotificationsModule.forRoot({ alertSources })`, served by the lib's
`GET /notification-alerts` per audience. An alert is what is open to do right
now, **always calculated**: `query(scope)` is one SQL statement (drizzle
`sql`, the scope bound) whose rows — `alert_id`, `subject_id`, `since`,
`variables` — are the open items of every kind of the domain, `union all`ed,
read when the alerts are asked for; each source has a test on a real
database. There is no alert table, no stored alert, no cache, no
"opened"/"resolved" event — and no `notification` domain in a project: the inbox, the deliveries, the preferences and the
devices are the lib's tables (`turystack-modeling-pattern` ›
`12-model-notification.md`). `createElement(`
never appears in a domain: a tree of nested calls hides the message it builds,
and the next template copies it. **[PRJ-15]**

**PRJ-16 — a background handler is one file, in its domain's folder, under what triggers it.**

`apps/workers/src/domains/<domain>/consumers/<name>.handler.ts` for a handler
that reacts — to an event (`eventbridge`, `eventbridge-sqs`), a file (`s3`) or
a table's change (`dynamodb-stream`) — and
`apps/workers/src/domains/<domain>/schedulers/<name>.handler.ts` for one a
schedule invokes (`schedule`). `<domain>` is the package under `domains/`
whose use-case the handler calls, so a handler is found from the domain it
serves, and a folder that names no domain names nothing; `consumers/` and
`schedulers/` split what answers a fact from what answers the clock, so a
domain's routines read in one listing. The file keeps the `*.handler.ts`
suffix and holds the `@Handler` class, its Nest module and
`export const handler = Serverless.create(...)` — one Lambda, one file. The
consumers a library ships are the exception, each directly under the folder
named after it: `src/notifications/send-notification.handler.ts` and
`src/database-translation/translate-content.handler.ts`. A handler that calls
a flow sits in the folder of the domain whose context the flow names. Its E2E mirrors the
path under `e2e/` (`e2e/domains/<domain>/schedulers/<name>.e2e.test.ts`,
`TST-8`); no unit test sits beside it, since it holds no logic. **[PRJ-16]**

**PRJ-17 — a workers handler is named by its domain's code and its intent.**

Every AWS resource of a handler is `<stage>-<project>-<dom>-<handler>-<type>`,
the type `fn`, `q`, `dlq`, `rule` or `sch`. `<dom>` is the 3-letter code of
the domain whose folder holds the handler — its business-rule id prefix,
lowercased (`BIL-14` → `bil`) — declared once per package of `domains/` in the
root `package.json`, `"turystack": { "domainCodes": { "billing": "bil" } }`,
each domain its own; a library's consumer has a fixed one (`notifications/` → `ntf`,
`database-translation/` → `trl`), and `domains/~orchestration` has none, since
no handler is its own. `<handler>` is the file's name,
`<name>.handler.ts`: the handler's intent in kebab-case, at most 25 characters
(`expire-checkout-sessions`). With a stage of at most 12 and a project of at
most 16, every name then fits AWS's 64 whole and reads in the console as what
it does — `mariaeduarda-acme-bil-expire-checkout-sessions-sch`, its
bundle `bil-expire-checkout-sessions.mjs`; the hash the libraries put past the
limit is only a safety net. The app's one role stays
`<stage>-<project>-workers-role`, never one per domain. **[PRJ-17]**

**PRJ-18 — a seed's data lives in `support/`, and its texts come in every content locale.**

An entity's `*.constants.ts` holds the invariants its rules read at run time —
a limit, a reserved key, a fixed id, a catalogue a use-case lists. The rows a
seed writes are not invariants: the platform's cancellation policies, the
roles the product ships, the default terms, the platform seller. They are
bootstrap content, read by the seed and by its tests, and they live in the
domain's `support/<domain>.seed.data.ts`, typed in
`support/<domain>.seed.types.ts` (`RoleSeed`, `EventKindSeed`), never
exported from the domain's barrel unless another package truly reads them.
Where one value is both — a role's `key` a guard compares — the invariant
stays in the constants (`OWNER_ROLE_KEY`, `SHIPPED_ROLE_KEYS`) and only the
content (name, description, rules) moves.

Every i18n field a seed writes carries its texts curated in **every** content
locale, never left to the machine translator: typed over the product's locales
(`Readonly<Record<(typeof CONTENT_LOCALES)[number], string>>`), so a missing
language is a compile error, with the reference declared
(`CONTENT_REFERENCE_LOCALE`). The seed writes the row through its repository
with the reference text, then `I18nService.writeCuratedTexts(table, id, {
field: { sourceLocale, texts } })` fills every locale. It converges: running
again rewrites only what the code changed, and only where the seed owns the
row — a row the product hands to the backoffice after the first write is
left alone once someone edited it.

```typescript
// domains/order/src/support/order.seed.data.ts
export const ORDER_CANCELLATION_POLICY_SEEDS: readonly OrderCancellationPolicySeed[] = [
  {
    is_default: true,
    name: { 'pt-br': 'Flexível', en: 'Flexible', es: 'Flexible', fr: 'Flexible', de: 'Flexibel' },
    rules: [{ days_after: 7, refund_percent: 100 }, { days_after: 30, refund_percent: 50 }],
  },
]

// domains/order/src/support/order.seed.ts
const policyCreated = await this.cancellationPolicyRepository.insert({ name: seed.name[CONTENT_REFERENCE_LOCALE], … })

await this.i18nService.writeCuratedTexts('order_cancellation_policy', policyCreated.order_cancellation_policy_id, {
  name: { sourceLocale: CONTENT_REFERENCE_LOCALE, texts: seed.name },
})
```

Text a screen shows — a label, a message — is the app's i18n, not the
database's. **[PRJ-18]**

**PRJ-20 — a variable is camelCase; snake_case is a key of data.**

What the code names — variable, parameter — is camelCase. The data keeps its
snake_case where it is a key — object key, type member, contract, column,
event — and is read there: `order.store_id`, never taken out by a
destructuring, renamed or not, a rest beside it or not. The two meet where an
object is built: `product_limit: productLimit`. To drop a key from a record:
`omit(input, ['partner_id'])` (`PRJ-22`). **[PRJ-20]**

```typescript
// ❌
async execute({ store_id }: GetProductLimitInput) {
  const product_limit = await this.productLimitService.read(store_id)

  return { product_limit }
}

// ✅
async execute(input: GetProductLimitInput) {
  const productLimit = await this.productLimitService.read(input.store_id)

  return { product_limit: productLimit }
}
```

**PRJ-21 — the result of a write says the resource and what happened to it.**

The variable reads with the event: `publish(ProductPublished, productPublished)`.
Many rows are plural (`productsArchived`), a read keeps the plain name
(`product`), and a loose value carries its context: `activeProducts` and
`productChanges`, not `active` and `changes`. So does a boolean a record
answers: `productDirty = product.isDirty()`, never `dirty`. Inside the entity
the record is the class, so `const draft = this.isDraft()` stands. **[PRJ-21]**

```typescript
// ❌
const dirty = product.isDirty()
const saved = await this.productRepository.update(product)

this.publisherService.publish(ProductPublished, saved)

// ✅
const productDirty = product.isDirty()
const productPublished = await this.productRepository.update(product)

this.publisherService.publish(ProductPublished, productPublished)
```

**PRJ-22 — a generic helper comes from `@turystack/utils`.**

Never rewrite one in a project. A new helper enters the library when it repeats
in three places and carries no business rule. Text, dates, money and phones are
rules of the domain. **[PRJ-22]**

```typescript
// ❌
const productIds = [...new Set(lines.map((line) => line.product_id))]
const total = lines.reduce((sum, line) => sum + line.amount, 0)

// ✅
const productIds = unique(lines.map((line) => line.product_id))
const total = sumBy(lines, (line) => line.amount)
```

**PRJ-23 — in an API's `src/`, each file has one place.**

The root holds `main.ts` and `app.module.ts` — and `serverless.ts`, the entry of
an API that runs on Lambda. `app.module.ts` only imports modules: it registers
no controller and configures no library. `modules/` has
three folders, one file per thing: `domains/`, a domain that needs
configuration, and the orchestration; `platform/`, a library the API configures;
`audiences/`, an audience with its controllers. `contract/` keeps `contract.ts`,
`design.ts` and `openapi.ts` at its root and the rest by what it is: `impact/`,
`fields/`, `routes/`, `document/`, `mocks/`. A test sits beside its file; one
that proves a rule across several contracts has no file of its own and goes to
`contract/tests/<domain>/`. An optional folder exists only when it has a
file. `i18n/` holds `index.ts` alone: the locales a person can have and the
base, with no text. The API resolves the locale and queues the notice; the
words of an e-mail or a push live once, in `apps/workers/src/i18n/`, one folder
per locale the product ships, since the worker is who translates and sends. **[PRJ-23]**

**PRJ-24 — `.env.example` is in the repository.**

An application with a config schema says what a person fills in to run it: the
names, never a secret, in its own `.env.example` or the root's. The `.gitignore`
that keeps the secrets out with `.env.*` takes the example with them, in
silence, so it carries `!.env.example` on the next line. **[PRJ-24]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| PRJ-1 | Inside a domain: entity schema → entity → table registration → use-case → orchestrator → controller/handler | constitutional | `manual` | Domain anatomy / ❌ |
| PRJ-2 | A shared capability is registered once at the consuming app's root, never wrapped again | constitutional | `gate:single-registration` | Dependency injection / ❌ |
| PRJ-3 | Schema, migration, entity and use-case live in a package, never inside a delivery app | constitutional | `gate:shared-artifact-placement` | The tree / ❌ |
| PRJ-4 | Every aggregate — the only one of a domain included — has its own folder under `entities/`, and no aggregate file sits at the root of `src/`; an aggregate is five files (schema, types, entity, mock, barrel), plus `{entity}.constants.ts` when it has a constant; its folder holds one `.entity.ts`, a child entity inside it (`ENT-12`); no types file covers the whole domain; a strong aggregate keeps the short name (`Product`), a weak entity (`turystack-modeling-pattern` › `TAB-19`) carries its context in folder, class, schema, types, mock and constants (`ShippingLabelSequence`, `UserSocialIdentity`, `NotificationPreference`) and in its table, key and foreign keys (`shipping_label_sequence_id`, `product_price_id` — `turystack-modeling-pattern` › `TAB-2`), a permission key unchanged | constitutional | `gate:domain-anatomy` · `manual` | Domain anatomy / ❌ |
| PRJ-5 | An operation is a folder under its context — `use-cases/{context}/{operation}/`, `orchestrators/{context}/{operation}/`, the context one aggregate of the domain — holding the operation and a barrel; its input is an internal type, never a schema | constitutional | `gate:domain-anatomy` · `gate:use-case-folder-context` | Domain anatomy / ❌ |
| PRJ-6 | Only the edges have schemas: an entity's schema is its aggregate's `{entity}.schema.ts`, in its domain; a route's request and response live in the `{resource}.controller.contract.ts` beside its controller. Any other schema under `domains/` — an operation's, a support file's — is a violation, and so is a domain importing the API or a leftover `packages/contract`. A `*.adapter.ts` keeps types too: a provider's real payload is not always what its docs say, so a schema there fails on what works | constitutional | `gate:contract-schema-placement` | The tree / ❌ |
| PRJ-7 | No awaited call inside a condition (`if`, `while`, ternary test): extract it into a named constant first (Extract Variable); a synchronous question (`user.isActive()`) reads in place, and a `for` header and a `switch` discriminant are not conditions of this law | constitutional | `gate:call-in-condition` | PRJ-7 / ❌ |
| PRJ-8 | No abbreviated name; an injected dependency, and its mock, is its type's name in lower camel case (`userRepository: Repository<'user'>`, `clockService: ClockService`) | constitutional | `gate:full-names` · `manual` | PRJ-8 / ❌ — the gate reads the forbidden list (`db`, `timeoutMs`, `deps`, `cwd`, `char` among them) as a word of every declaration, class member, type, path, object key and CSS class, the `I` prefix (`IPublisherAdapter`) and `Param`/`Params` in a type's name, and a collaborator (`*Service`, `*Repository`, `*UseCase`, `*Adapter`…) against its type; an abbreviation off the list is review |
| PRJ-9 | A config file (`*.config.*`, `*.setup.*`, `*.global.*`) lives at its package root; no `src/test/` folder — a domain's test helpers live in `src/support/test/`, the API's E2E helpers in `e2e/support/` | constitutional | `gate:config-at-root` | The tree / ❌ |
| PRJ-10 | Human text writes the project's name in Title Case; the lowercase slug only as an identifier | constitutional | `gate:project-name-case` | PRJ-10 / ❌ |
| PRJ-11 | A domain's `support/` holds only the transversal — exceptions, providers, seed, `crypto/` (a port is the domain's `src/ports/`, never `support/ports/`, `ADP-L1`); no function in it takes or injects a `Repository`, and none runs an operation (its tests and `*.seed.ts` excepted — the seed is the bootstrap) — a rule goes to its entity, a read or write to a use-case of its context | constitutional | `gate:support-no-repository` · `gate:support-no-operation` · `manual` | Domain anatomy / ❌ |
| PRJ-12 | Every domain constant is declared in its entity's `{entity}.constants.ts`; an adapter module's tokens in `adapters/{name}/{name}.constants.ts`; an `export const UPPER_CASE` anywhere but a `*.constants.ts`, a port's token in its `ports/{name}/{name}.port.ts` (`ADP-L1`), `packages/database/src/schema/<domain>.enums.ts` (a column's closed set, `TAB-4`) or a domain's `support/<domain>.seed.data.ts` (a seed's rows, `PRJ-18`) is refused | constitutional | `gate:constants-file` | Domain anatomy / ❌ |
| PRJ-13 | A doc comment only on reusable code (libraries, `packages/*`, transversal `support/`); none in a controller, use-case, orchestrator or entity beyond a one-line why; no comment ever names a law id | constitutional | `gate:no-law-id-in-code` · `manual` | PRJ-13 / ❌ — the gate reads the law ids; whether a comment earns its place is review |
| PRJ-14 | A blank line before and after every method, accessor and constructor of a class — the constructor's `) {}` and the next decorator included; consecutive fields may stay together — and between import groups | constitutional | `gate:section-spacing` | PRJ-14 / ❌ |
| PRJ-15 | Each domain declares its own notifications in `domains/<domain>/src/notifications/`: its calculated alerts (`alerts/<name>.alert.ts`, `defineNotificationAlert`; `<domain>.alerts.ts` the domain's one `defineNotificationAlertSource` SQL statement, with a database test; never stored, no `notification` domain), its topics (`<name>.topic.ts`, listed by `<domain>.topics.ts`) and the templates they use, beside them — `emails/<name>.email.tsx` (body in JSX) with its render test, `whatsapp/<name>.whatsapp.ts` with its test, nothing else in a channel folder; only the topic imports its templates; no shared templates package; a domain never imports another domain's topics or templates; no `createElement(` in a domain's source | constitutional | `gate:email-template-jsx` | PRJ-15 / ❌ |
| PRJ-16 | A `*.handler.ts` of `apps/workers/src` is `domains/<domain>/consumers/<name>.handler.ts` (an event, a file, a table's change) or `domains/<domain>/schedulers/<name>.handler.ts` (a schedule), `<domain>` a package of `domains/`, or a library consumer directly under its own folder (`notifications/`, `database-translation/`); no unit test beside a handler — its E2E mirrors the path under `e2e/` (`TST-8`) | constitutional | `gate:handler-placement` | The tree / ❌ |
| PRJ-17 | A workers handler's name — its file, `<name>.handler.ts` — is its intent in kebab-case, at most 25 characters; every package of `domains/` but `~orchestration` has a 3-letter code of its own (its rule id prefix, lowercased) in the root `package.json` › `turystack.domainCodes`, `ntf` and `trl` taken by the library consumers; a handler's AWS names are `<stage>-<project>-<dom>-<handler>-<type>` | constitutional | `gate:handler-name-length` · `gate:domain-codes` | The tree / ❌ |
| PRJ-18 | A seed's rows live in the domain's `support/<domain>.seed.data.ts`, typed in `support/<domain>.seed.types.ts` — never in an entity's `*.constants.ts` (no `*_SEEDS`, no `*Seed` type, no list of written content only the seed reads) nor a `*Seed` type in an entity's `*.types.ts`; every i18n field a seed writes gets its curated texts in every content locale (`I18nService.writeCuratedTexts`), typed so a missing locale is a compile error, with the reference locale declared | constitutional | `gate:seed-data-placement` · `gate:seed-i18n-curated` | Domain anatomy / ❌ |
| PRJ-19 | A calendar day in a time zone — its date, its first instant, the next day's — comes from `@turystack/units` (`dateInZone`, `addDaysToDate`, `dayInZone`), never from arithmetic over 24 hours or a helper of the domain: a day with a clock change has 23 or 25 | constitutional | `gate:day-from-units` | PRJ-12 / ❌ |
| PRJ-20 | A variable and a parameter are camelCase; a snake_case key — object key, type member, contract, column, event — is read where it lives (`order.store_id`), never destructured — not renamed, not beside a rest: `omit(input, ['partner_id'])` drops it —, and an object is built with `product_limit: productLimit` | constitutional | `gate:variables-camel-case` | PRJ-20 / ❌ |
| PRJ-21 | A variable that holds the result of a write carries the resource and what happened to it (`productPublished`), as its event reads, never a bare `saved` or `created`; a loose value carries its context (`activeProducts`), and so does a boolean a record answers (`productDirty = product.isDirty()`), `this.…` inside the entity aside | constitutional | `gate:write-result-names` · `gate:record-predicate-names` · `manual` | PRJ-21 / ❌ |
| PRJ-22 | A generic helper — lists, objects, numbers, control — comes from `@turystack/utils`, never rewritten in a project; one enters the library when it repeats in three places and carries no business rule; text, dates, money and phones are rules of the domain | constitutional | `gate:utils-hand-made` · `manual` | PRJ-22 / ❌ — the gate reads the shapes that can be nothing else (`[...new Set(x)]`, `.filter(Boolean)`, a `reduce` that only adds, `Object.fromEntries(Object.entries(…))`, a `Map` by a key, a function named as a helper); a loop that groups or counts is review |
| PRJ-23 | An API's `src/` has one shape: at the root only `main.ts`, `serverless.ts` when the API runs on Lambda, and `app.module.ts`, which imports modules and neither registers a controller nor configures a library; `modules/` holds only `domains/`, `platform/` and `audiences/`; `contract/` holds `contract.ts`, `design.ts` and `openapi.ts`, and only the folders `impact/`, `fields/`, `routes/`, `document/`, `mocks/` and `tests/`; a test sits beside its file, and only one with no file of its own is in `contract/tests/<domain>/`; `i18n/` holds `index.ts` alone, the list of locales, and the texts sent to a person are in `apps/workers/src/i18n/`; an optional folder exists when it has a file | constitutional | `gate:api-source-shape` · `manual` | The tree / ❌ — the gate reads every `apps/<api>` with an `app.module.ts`; the domain a test of `contract/tests/` is filed under is review |
| PRJ-24 | An app with a config schema has a `.env.example` in the repository, its own or the root's, with the names and no secret; the `.gitignore` that has `.env.*` has `!.env.example` after it | constitutional | `gate:env-example-versioned` | The tree / ❌ — the gate asks whether the file is versioned, never what it holds |
| PRJ-L1 | `@turystack/backend-config` is the source of truth for lint, format and TypeScript; a project never redefines those rules locally | stack lint | `gate:config-extends` | Dependency injection / ❌ |

Ids are stable across versions. A gap in the numbering is a law that moved to
the constitution — the table below says where it went.

## The database package

One file of tables per domain, with the closed sets of its columns beside it:

```text
packages/database/src/
├── schema/
│   ├── iam.ts                  iamTables, iamRelations
│   ├── iam.enums.ts            SESSION_CLIENTS, OTP_PURPOSES
│   ├── billing-account.ts      a domain too long for one file splits by context,
│   ├── billing-invoice.ts      <domain>-<context>
│   ├── billing.enums.ts        and keeps one file of enums
│   ├── columns.ts              a column every table repeats (created_at, updated_at)
│   └── database.ts             databaseSchema, databaseRelations: every domain, joined
├── queries/                    search conditions two domains share, each with its test
└── index.ts
```

A domain's file holds its tables in one `defineDatabaseSchema((schema) => ({ … }))`
and its relations beside them; `schema/database.ts` only spreads them. A
foreign key to another domain's table goes through the `tables` argument, so no
domain's file imports another's; the relation over it is the join a read uses
(`REP-10`). A one-file `database.schema.ts` with
`database.enums.ts` is still read by every gate.

The order of the columns in a table is a decision, not an alphabet: the formatter
never sorts the keys of a file under `src/schema/`.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-LAY-2` | The domain imports no infrastructure; adapters are quarantined behind its ports. | `domains/` imports no controller and no Nest transport; a use-case injects the port's `Symbol` from `ports/`; nothing in the domain but `{domain}.module.ts` and the adapter's own files imports from `adapters/` |
| `ARC-LAY-4` | A cross-module action goes through each public operation; a read joins. | a flow of `domains/~orchestration` calls the public operations of A and B; neither domain runs the other's nor writes its tables, and a read reaches its rows by a relation (`REP-10`) |
| `ARC-LAY-5` | The barrel exposes the public surface. | `domains/{domain}/index.ts`; no import reaching inside another domain |
| `ARC-LAY-6` | Organization by domain/feature; no mandatory technical-layer folder. | `domains/{capability}/`, never `src/infrastructure/` |
| `ARC-LAY-7` | A helper lives with its owner. | a rule is its entity's; `support/` only for the transversal, never a function over a `Repository` (`PRJ-11`) |
| `ARC-LAY-8` | Infra covered by a lib is used directly, never wrapped; an integration without a lib sits behind a port of its domain, its adapter in that domain. | inject the lib's service; no `CacheModule` of your own; `domains/{domain}/src/ports/` + `domains/{domain}/src/adapters/{name}/`, configured through `{Domain}Module.registerAsync` |
| `ARC-LAY-9` | An operation never calls another operation. | `use-cases/` never import `use-cases/`; composition lives in the domain's `orchestrators/`, or in `domains/~orchestration` when it crosses domains |
| `ARC-CTR-9` | The contract is the entity schemas and the routes beside their controllers. | the domain holds its entity schemas; each `{resource}.controller.contract.ts` holds its routes and mocks; `apps/api/src/contract/contract.ts` assembles them; a frontend never imports either. `defineRoute`, `defineContract`, `failure`, `serveContract` and `diffContract` come from `@turystack/nestjs-server/contract` |
| `ARC-DEL-1` | The delivery boundary is thin. | `controllers/` translate and delegate |
| `ARC-TOP-3` | An app registers only the provider closure it consumes. | each app's own modules register its closure: in an API, `modules/domains/` (`PRJ-23`) |
| `ARC-TOP-4` | A folder exists when it has real code. | no `.gitkeep` layer placeholders |
| `ARC-TOP-6` | Config is validated at boot and read through a typed service. | `config.schema.ts` + injected config; no `process.env` downstream |
| `ARC-TOP-8` | One spelling per variable, from the catalog. | `defineConfigSchema({ ...envSchema('DATABASE_URL', 'PORT'), MY_KEY: z.string() })` — catalogued keys only through `envSchema` (`@turystack/nestjs-config`) |

---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack)

### The tree

There is one tree. A product with a single API and a product with six apps have
the same shape, because the domain is a package either way — the second app
costs a folder, never a refactor.

```text
apps/
├── api/                          delivery: HTTP, one audience per surface
│   ├── vitest.config.ts          every config at the package root
│   ├── vitest.setup.ts
│   ├── vitest.e2e.config.ts      the E2E suite on the local target
│   ├── vitest.e2e.smoke.config.ts …its smoke(…) cases on the local target
│   ├── vitest.smoke.config.ts    …its smoke(…) cases on a stage
│   ├── vitest.e2e.full.config.ts …every case on a stage
│   ├── vitest.e2e.local.ts       the local target's setup: the e2e database, the app started
│   ├── e2e/                      the E2E suite, outside src
│   │   ├── console/
│   │   │   └── sales/
│   │   │       └── order.e2e.test.ts   one per controller per audience, mirroring controllers/
│   │   ├── test/
│   │   │   └── test-audience.e2e.test.ts
│   │   ├── support/              database, harness, local-api, local-target, serve, targets
│   │   └── scenarios.exempt.ts   the scenarios no E2E can reproduce, with the reason
│   └── src/                      by role
│       ├── main.ts               only Server.create
│       ├── app.module.ts         imports the modules, nothing else (PRJ-23)
│       ├── modules/
│       │   ├── domains/          one file per domain that needs configuration, and the orchestration
│       │   │   └── sales.module.ts       one domain's provider closure
│       │   ├── platform/         one file per configured library: access, database, events, oauth…
│       │   │   └── database.module.ts
│       │   └── audiences/        one file per audience, with its controllers
│       │       └── console.module.ts
│       ├── config/
│       │   └── config.schema.ts
│       ├── contract/
│       │   ├── contract.ts       defineContract: every controller's routes, the seed and the session
│       │   ├── openapi.ts        writes openapi/{audience}.json, what react-query-sdk and native-molda read
│       │   ├── design.ts         serveContract, what `pnpm design` runs
│       │   ├── impact/           what each action affects
│       │   ├── fields/           fields and shapes several contracts use
│       │   ├── routes/           routes a library serves, declared for the contract
│       │   ├── document/         what changes in the published OpenAPI
│       │   ├── mocks/            the Design's examples that belong to no controller
│       │   └── tests/
│       │       └── sales/        tests of a rule across several contracts
│       ├── database/
│       │   └── seed.ts
│       ├── controllers/
│       │   └── {audience}/
│       │       └── {domain}/
│       │           └── order/    one folder per resource
│       │               ├── order.controller.ts
│       │               └── order.controller.contract.ts  its routes, request, response and mocks
│       ├── notifications/        the product's topics, alerts, categories and audiences, for the library
│       ├── oauth/                classes the sign-in library calls, over the iam domain
│       ├── support/              what several controllers use at run time
│       ├── i18n/                 index.ts alone: the locales, no text (PRJ-23)
│       └── testing/
│           └── sales-test-tenant.factory.ts  what the test audience hands a run: tenant, operator
├── auth/                         the sign-in application
├── console/                      one app per audience
└── workers/                      delivery: every background handler, one Lambda each
    ├── e2e/                      each handler's E2E, its path under src/ mirrored
    │   ├── notifications/
    │   │   └── send-notification.e2e.test.ts
    │   └── domains/
    │       └── order/
    │           ├── consumers/
    │           │   └── confirm-payment.e2e.test.ts
    │           └── schedulers/
    │               └── expire-orders.e2e.test.ts
    └── src/
        ├── workers.module.ts     AppWorkersModule: the one WorkersModule.register every handler imports (BGH-7)
        ├── config/
        │   └── config.schema.ts
        ├── i18n/                 the words of what is sent to a person, one folder per locale
        ├── notifications/
        │   └── send-notification.handler.ts   the notification consumer the project is born with
        └── domains/
            └── order/            the domain package the handler delivers: @acme/order
                ├── consumers/    what reacts: an event, a file, a table's change
                │   └── confirm-payment.handler.ts  the handler, its module and `handler`
                └── schedulers/   what a schedule invokes
                    └── expire-orders.handler.ts
domains/                          one package per domain
├── ~orchestration/               @acme/orchestration — what crosses domains, and nothing else
│   └── src/
│       ├── flows/
│       │   └── order/            the context: the aggregate the flow is about
│       │       └── place-order/  place-order.flow.ts, .types.ts, .flow.test.ts, index.ts
│       ├── steps/                only what two flows repeat, the same layout
│       ├── orchestration.providers.ts
│       └── index.ts
├── identity/                     @acme/identity
└── order/                        @acme/order
    ├── package.json
    └── src/
        ├── entities/             one folder per aggregate, the only one included
        │   └── order/
        │       ├── order.schema.ts       the entity, written in the Design
        │       ├── order.types.ts        the row, inferred from the schema beside it
        │       ├── order.entity.ts       the invariants; a child entity (OrderUsage) stays in it (ENT-12)
        │       ├── order.constants.ts    only when the entity has a constant
        │       ├── order.mock.ts
        │       └── index.ts              the way in, from any other folder
        ├── database.tables.ts    the tables this domain owns: entity, soft delete
        ├── order.module.ts       only with adapters: OrderModule.registerAsync and the options they need
        ├── ports/                only for an integration no library covers, one folder per port
        │   └── payment/          payment.port.ts (interface + Symbol), payment.types.ts — no index.ts
        ├── adapters/             …and its adapter, behind that port (07-adapters.md)
        │   └── payment/          payment.module.ts, payment.types.ts, stripe/stripe.adapter.ts
        ├── notifications/        only when the domain notifies — everything it sends (PRJ-15)
        │   ├── order.topics.ts   the list the apps register
        │   ├── order-shipped.topic.ts    one per topic (defineTopic); imports its templates
        │   ├── emails/           one <name>.email.tsx per e-mail (JSX), its <name>.email.test.tsx
        │   ├── whatsapp/         one <name>.whatsapp.ts per template, its <name>.whatsapp.test.ts
        │   ├── order.alerts.ts   the domain's one alert source (defineNotificationAlertSource: one SQL statement), with its DB test
        │   └── alerts/           one <name>.alert.ts per alert kind (defineNotificationAlert), never stored
        ├── support/
        │   └── order.exceptions.ts
        ├── use-cases/
        │   └── order/            the context: one aggregate
        │       └── create-order/
        │           ├── create-order.use-case.ts
        │           ├── create-order.types.ts internal, no schema
        │           ├── create-order.use-case.test.ts
        │           └── index.ts
        ├── orchestrators/        only when an operation composes use-cases of this domain
        │   └── order/
        │       └── checkout/
        │           ├── checkout.orchestrator.ts
        │           ├── checkout.types.ts
        │           ├── checkout.orchestrator.test.ts
        │           └── index.ts
        └── index.ts
packages/                         shared: backend, frontend, or both
├── database/                     @acme/database — schema, relations, enums, readers, drizzle/
├── theme/                        @acme/theme — the theme, as one stylesheet
├── web-ui/                       @acme/web-ui — what the web apps share; it fetches nothing
├── oauth-clients/                @acme/oauth-clients — who may sign a person in
└── support/                      only once the reuse actually exists
```

- `apps/api/src` is organized by role. `controllers/{audience}/{domain}/{resource}/`
  holds `{resource}.controller.ts` and its route contract
  `{resource}.controller.contract.ts` (`CTL-12`), and nothing else (`CTL-10`).
  `notifications/`, `oauth/`, `support/` and the folders inside `modules/` and
  `contract/` are born with their first file (`ARC-TOP-4`).
- The E2E suite lives outside `src`, in `apps/api/e2e/`: one
  `{audience}/{domain}/{resource}.e2e.test.ts` per controller, the helpers in
  `e2e/support/`, the scenarios no E2E can reproduce in
  `e2e/scenarios.exempt.ts` (`TST-18`). Nothing in `src` is test
  code: `src/testing/` is the product code the test audience calls to hand a
  run its tenant and its operator.
- A class a library calls back is an entry point of the app that registers it,
  not a port of the domain: the session ledger of the authorization server
  lives in `apps/api/src/oauth/session-ledger.ts` and calls the domain's
  use-cases, as a controller does.
- A domain's `ports/` and `adapters/` are born only when an integration not
  covered by the libs exists, and both live in the domain that needs it — never
  in `apps/api`, `apps/workers` or a package (`ADP-L1`). The app hands the
  domain's module the values its adapters need
  (`{Domain}Module.registerAsync`, from its own `config.schema.ts`,
  `ARC-TOP-6`) and imports from the domain only that module, its use-cases and
  its orchestrators — never an adapter. Notifying is not one: the use-case
  sends its domain's topic with `notificationService.send` (the topic imports
  its templates, beside it in the domain's `notifications/`, `PRJ-15`), and the
  `@turystack/nestjs-notifications` worker on its queue renders and delivers
  it (`EVT-4`, `07-adapters.md`).
- `apps/workers/src` holds one file per handler (`PRJ-16`):
  `domains/{domain}/consumers/{name}.handler.ts` or
  `domains/{domain}/schedulers/{name}.handler.ts`, `{domain}` the package
  under `domains/` whose use-case it calls, holds the `@Handler` class, its
  Nest module and `export const handler = Serverless.create(...)`. The library
  consumers are the exception, each under its own folder:
  `notifications/send-notification.handler.ts`,
  `database-translation/translate-content.handler.ts`. The E2E
  mirrors the path under `e2e/` (`TST-8`); nothing sits beside a handler —
  it holds no logic, and the use-case it calls has the unit and database
  cases.
- A handler's `{name}` is its intent in kebab-case, at most 25 characters
  (`PRJ-17`): `expire-checkout-sessions.handler.ts`, class
  `ExpireCheckoutSessionsHandler`. Its resources are
  `<stage>-<project>-<dom>-<name>-<type>` — `fn`, `q`, `dlq`, `rule`, `sch` —
  `<dom>` the 3-letter code the root `package.json` gives `{domain}`:

  ```json
  { "turystack": { "domainCodes": { "iam": "iam", "billing": "bil", "billing-catalog": "cat" } } }
  ```

  The code is the domain's rule id prefix lowercased, one per package of
  `domains/`, none shared; `ntf` (`notifications/`) and `trl`
  (`database-translation/`) are the library consumers'. The bundle is
  `<dom>-<name>.mjs` and the Lambda handler `<dom>-<name>.handler`
  (`workersBundleName` of `@turystack/nestjs-events/names` spells it), and
  the one role of the app is `<stage>-<project>-workers-role`. Renaming a
  deployed handler recreates its queues under the new name: drain them
  first.
- `app.module.ts` only imports modules (`PRJ-23`). A domain's closure is
  `modules/domains/{domain}.module.ts`; a library's configuration,
  `modules/platform/{library}.module.ts`; an audience's controllers,
  `modules/audiences/{audience}.module.ts`, which imports the domains it serves:

  ```typescript
  // apps/api/src/app.module.ts
  @Module({
    // the audiences first: Nest matches a path in the order the modules come in
    imports: [ConsoleAudienceModule, SalesDomainModule, AccessPlatformModule, DatabasePlatformModule],
  })
  export class AppModule {}

  // apps/api/src/modules/audiences/console.module.ts
  @Module({ controllers: [OrderConsoleController], imports: [SalesDomainModule] })
  export class ConsoleAudienceModule {}
  ```
- `main.ts` contains only `Server.create`.
- A multi-audience API adds only the `{audience}/` level, in `controllers/` and
  in `e2e/`; each route contract sits beside its controller.
  It stays one app: `ARC-TOP-1` gives an app its own lifecycle, and two
  audiences that deploy together do not have one.

### The scope

Every package the repository owns is scoped by the repository's own name —
`@acme/order`, `@acme/database` — and `acme` above stands in for whatever the
product is called. A fixed scope such as `@repo` reads the same in every
repository on the machine, which is exactly when it stops carrying information:
the import says a package is internal, and nothing about which product it is
internal to.

### One package per domain

A domain is a package, not a folder. That is what turns `ARC-LAY-4` from a rule
someone has to notice into something the toolchain refuses:

- Depending on another domain is a line in `package.json` —
  `"@acme/billing": "workspace:*"` — so the dependency is declared where
  dependencies are read. A domain declares one only for a type or an entity
  schema it shows; an operation of another domain is a flow's to call
  (`gate:domain-no-other-operation`), and a join needs no dependency: the
  relation is `packages/database`'s.
- A cycle between two domains fails `tsc -b`. The build orders the packages by
  their references, and a reference cycle has no order.
- Reaching past a barrel is a resolution error, not a convention: `@acme/order`
  resolves to what `index.ts` exports and to nothing else.

Each domain publishes its own codes, under its own name (`ARC-ERR-1`): the
prefix is the domain's, one package cannot be two domains, and the code is
declared beside the rule that raises it.

- `@acme/<domain>` holds that domain's entity schemas, types, entities, table
  registrations, use cases, orchestrators, codes, and the ports and adapters
  of the integrations it needs — and exports the entity schemas, the use cases,
  the orchestrators, the types they take, the codes and, when it has adapters,
  its module and that module's options type — which is its public surface. It
  never exports an adapter nor a port: a port stands for a provider outside
  the system (`ADP-7`), and only its own domain speaks to it. It imports
  nothing from the API.
- `@acme/orchestration` (`domains/~orchestration`) is the one package that
  runs the operations of several domains, and no domain depends on it. It
  holds flows and steps, no table, entity, port or rule (`UC-16`,
  `04-use-cases.md` › *Flows and steps*). The `~` sorts it apart from the
  domains, which it is not one of.
- `apps/api` holds the rest of the contract: each controller's routes,
  requests, responses and mocks in the `{resource}.controller.contract.ts`
  beside it, picked from the domains' entity schemas, and their assembly in
  `src/contract/contract.ts`. A route declares the codes it answers from its domain's
  catalogue (`exceptions`, `ARC-ERR-1`), which only works because the API
  already depends on the domain. A frontend imports neither: it consumes the
  SDK generated from `apps/api/openapi/{audience}.json` (`ARC-CTR-9`). The mocks
  are read only by `design.ts` and by the contract's proof, never by a module
  the API boots.
- `@acme/database` holds the schema, relations, migrations and the
  `DatabaseServiceRegistry` augmentation.
- APIs and handlers are delivery apps: they compose modules and import
  operations from the domain packages they actually deliver.
- Each app has its own configuration and registers only the libs it needs; a
  domain with adapters gets its values from each app that delivers it, through
  `{Domain}Module.registerAsync`.

### Domain anatomy

Each file has a role. An exclusive 1:1 sub-resource belongs to the aggregate; it
does not become a separate domain. A use-case lives in
`use-cases/{context}/{operation}/`; an operation that composes use-cases of the
domain lives in `orchestrators/{context}/{operation}/`, and one that composes
several domains in `domains/~orchestration/src/flows/{context}/{operation}/`
(`PRJ-5`, `04-use-cases.md` › *Orchestrators*, *Flows and steps*). The context is the aggregate the operation belongs to, and
it decides the one repository a use-case may inject (`UC-8`). The barrel
exposes only the domain's public API — use-cases and orchestrators alike.

There is no domain repository, with no exception: a use-case injects the
table's repository from `@turystack/nestjs-database`
(`@InjectRepository('order') private readonly orderRepository: Repository<'order'>`
— the table in the token, the type's full name in the field, `PRJ-8`), and the hydration, soft delete, pagination and
not-found a wrapper used to hold are the library's (`05-repositories.md`). What
a table needs beyond rows — its entity, its soft delete — the domain declares
once, in `src/database.tables.ts`.

### A domain with more than one aggregate

The tree above is a domain with one aggregate, and its aggregate already has its
folder under `entities/`. A domain that holds several — identity holds the
person, the organizations they act for, the roles those carry and the codes they
sign in with — is the same layout with more folders: each aggregate its own,
with the same five files, and no aggregate file at the root of `src/`
(`PRJ-4`). There is no second layout to migrate to when the second aggregate
arrives:

```text
domains/iam/src/
├── entities/
│   ├── user/
│   │   ├── user.schema.ts        the entity, its closed sets and its Identity
│   │   ├── user.types.ts         the row and its closed sets, inferred from the schema
│   │   ├── user.entity.ts        the invariants, and the helpers that serve them
│   │   ├── user.mock.ts          the builder a test writes with
│   │   └── index.ts              the way in, from any other folder
│   ├── otp/
│   │   ├── otp.constants.ts      MAX_OTP_ATTEMPTS, OTP_CODE_LENGTH, the issue limits per purpose
│   │   └── …                     the same five files
│   ├── organization/ · membership/ · invitation/ · role/
│   └── permission/ · session/ · workspace/ · user-social-identity/   weak (TAB-19): it lives only in the user's context, so its name carries it
├── database.readers.ts           which rows each kind of reader sees, per table (REP-13)
├── database.tables.ts            every table this domain owns, with its entity and its readers
├── support/
│   ├── crypto/                   the hash the password and the code share
│   ├── iam.authority.ts          who acts: the person and the keys their role holds
│   ├── iam.exceptions.ts         the codes this domain publishes
│   ├── iam.providers.ts
│   ├── iam.seed.data.ts          the roles the product ships
│   └── iam.seed.ts               brings the database in line with the catalogue
├── use-cases/
│   ├── organization/
│   │   ├── create-organization/
│   │   └── list-organizations/   own and platform: one operation, { member_id?, kind? }
│   ├── otp/
│   │   └── create-otp/           every purpose: { purpose, target }
│   ├── session/
│   │   └── revoke-sessions/      one, other or all: { user_id, session_id?, keep_session_id? }
│   └── user/
│       └── create-user/
│           ├── create-user.types.ts          its input, an internal type
│           ├── create-user.use-case.ts       the operation, CreateUserUseCase
│           ├── create-user.use-case.test.ts
│           └── index.ts                what the domain's own barrel imports
├── orchestrators/
│   ├── user/
│   │   └── sign-up/              sign-up.orchestrator.ts: create-user → create-organization → create-workspace → create-membership
│   └── session/
│       └── complete-sign-in/     the step that closes the OAuth authorization in progress
└── index.ts
```

- **No file covers the whole domain.** An `iam.types.ts` holding every row is a
  file every folder imports from, and the type an operation needs stops being
  findable from the operation (`PRJ-4`).
- **A row is not published beside its entity.** `User` is the entity; a
  `UserRecord` next to it names the same shape twice. Where the row is needed —
  the mock's overrides — it is
  `z.infer<typeof userSchema>`, with `userSchema` imported from the aggregate's
  `user.schema.ts` in the file that needs it.
- **Every aggregate is the same five files**, and a sixth, `{entity}.constants.ts`,
  once a rule of it reads a constant (`PRJ-12`). Schema, types, entity, mock,
  barrel — including the ones that look like they need less. An aggregate with
  no schema is a table the Design never wrote down; one with no entity is a row
  with nowhere to put its invariants; one with no mock is a test that builds the
  entity by hand. The schema is the domain's because the routes beside the API's
  controllers pick from it (`PRJ-6`). A repository is not among them: the
  table's comes from the library (`REP-1`).
- **One registration covers the domain's tables.** `database.tables.ts` names
  each table the domain owns, with its entity and soft delete — a declaration
  of ownership, not a schema, so it is the one file that spans the aggregates.
- **A pure helper lives in its entity, as a static.** Hashing a password is
  `User.hash`, slugging a name is `Organization.slugify`, minting a code is
  `Otp.generateCode`. A `user.password.ts` beside the entity is a second place
  the reader has to find, and the entity is already the thing that owns the
  rule. So does a rule over its state that an operation used to compute beside
  it: whether a membership reaches a workspace is `Membership`'s, retrying a
  taken slug is `Organization`'s. What no aggregate owns — the scrypt primitive
  both the password and the code use — goes to `support/crypto/` (`PRJ-11`).
- **A bootstrap is not an operation.** The seed exists to make the database
  agree with the catalogue in the source; nobody calls it to get something done,
  and it belongs beside the catalogue it mirrors rather than in `use-cases/`.
- **The operation holds an internal type, never a schema.** `create-user.types.ts`
  sits with `create-user.use-case.ts` and is typed by indexed access on the aggregate's types;
  the request the boundary validates is in the controller's
  `.controller.contract.ts` (`PRJ-5`, `PRJ-6`).
- **What leaves the package is the entity schemas, the operations and the types
  they take.** The API's route contracts pick from the schemas. The entities and
  the table registration are how the domain works, not what it offers — the
  barrel exports neither, and the app root imports the registration
  by its own path (`ARC-LAY-4`, `ARC-LAY-5`).
- **The order still runs one way** (`PRJ-1`): the entity schema imports nothing
  else of its domain, and the domain imports nothing from the API; an aggregate's types are imported by its entity, the table registration
  and any operation; an operation's types are imported by that operation and by
  the barrel, and by nothing else.

Two operations here have no `*.types.ts`, and that is the rule rather than an
exception to it: `find-access-profile` implements a signature the access library owns
and `seed-iam` takes nothing. A file that exists to satisfy a pattern rather
than to hold something is the `.gitkeep` `ARC-TOP-4` refuses.

`support/` holds what is transversal and nothing else (`PRJ-11`). Inside a
domain that is its exceptions, its providers, its seed and its primitives
(`support/crypto/`); its ports are `src/ports/` and their adapters
`src/adapters/` (`ADP-L1`). It takes no
business rule, no function that receives or injects a `Repository`, no
infrastructure client, logger, configuration or lib wrapper. A catalogue is
not transversal either: the permission catalogue is
`entities/permission/permission.constants.ts` (`PRJ-12`). What one aggregate
could own belongs to that aggregate; what reads or writes a table is a
use-case of that table's context. Code shared across apps is born as an
explicit package (`packages/support`) only once the reuse exists — never in
advance.

### A weak entity, end to end

`turystack-modeling-pattern` › `TAB-19` decides that an entity is weak. This
section shows every place its name then appears, with one entity:
`ShippingLabelSequence`. It is the counter that issues shipping's labels (`LBL`
and four digits), one row per organization. It belongs to no shipment, and it
means nothing outside shipping, so its context is the domain. Every name below
is the whole name, `shipping-label-sequence`, in the form each place spells it.

**The table** — `packages/database/src/schema/shipping.ts`. The domain prefix
is written once, because the context is the domain's own word. The key is the
whole name + `_id`, as `turystack-modeling-pattern` › `TAB-2` gives a weak
entity — never `label_sequence_id`, and every foreign key that points at the
row carries the same `shipping_label_sequence_id`. The key is the table's
prefixed id (`turystack-modeling-pattern` › `TAB-20`, id prefix `sls`),
generated by the repository on insert; a foreign key names the prefix of the
table it points at:

```typescript
shipping_label_sequence: schema.table('shipping_label_sequence', {
  shipping_label_sequence_id: schema.id('sls'),
  organization_id: schema.idRef('org').notNull(),
  prefix: schema.text().notNull(),
  last_number: schema.integer().notNull(),
  // created_at, updated_at, created_by, updated_by
})
```

**The files.** The domain's folders and the API's controller folder carry the
same name:

```text
domains/shipping/src/
├── entities/
│   └── shipping-label-sequence/
│       ├── shipping-label-sequence.schema.ts      shippingLabelSequenceSchema, shippingLabelSequenceIdentitySchema
│       ├── shipping-label-sequence.types.ts       ShippingLabelSequencePrefix
│       ├── shipping-label-sequence.entity.ts      class ShippingLabelSequence
│       ├── shipping-label-sequence.constants.ts   SHIPPING_LABEL_SEQUENCE_PREFIX_PATTERN, SHIPPING_LABEL_SEQUENCE_NUMBER_DIGITS
│       ├── shipping-label-sequence.event.ts       ShippingLabelSequencePrefixChanged
│       ├── shipping-label-sequence.mock.ts        mockShippingLabelSequence
│       └── index.ts
├── database.tables.ts                             shipping_label_sequence: { entity: ShippingLabelSequence }
└── use-cases/
    └── shipping-label-sequence/                   the context is the entity's folder (PRJ-5)
        ├── get-shipping-label-sequence/           GetShippingLabelSequenceUseCase
        ├── list-shipping-label-sequences/         ListShippingLabelSequencesUseCase
        └── change-shipping-label-sequence-prefix/ ChangeShippingLabelSequencePrefixUseCase
apps/api/
├── src/controllers/console/shipping/
│   └── shipping-label-sequence/
│       ├── shipping-label-sequence.controller.ts           ShippingLabelSequenceController
│       └── shipping-label-sequence.controller.contract.ts  shippingLabelSequenceConsoleRoutes
└── e2e/console/shipping/
    └── shipping-label-sequence.e2e.test.ts
```

**The schema, the mock, the event and the table registration** — in the
entity's folder and at the domain's root:

```typescript
// shipping-label-sequence.schema.ts — every export opens with the entity's name (SCH-5)
export const shippingLabelSequenceSchema = z.object({
  shipping_label_sequence_id: PrefixedIdSchema('sls').meta({ description: 'Shipping label sequence id', example: 'sls_00VU0cQuuewdLc3xv0fiOLzK' }),
  organization_id: organizationSchema.shape.organization_id,
  prefix: z.string().meta({ description: 'Prefix of the next labels', example: 'LBL' }),
  last_number: z.number().int().min(0).meta({ description: 'Last number issued', example: 214 }),
  // created_at, updated_at, created_by, updated_by
})

export const shippingLabelSequenceIdentitySchema = shippingLabelSequenceSchema.pick({
  shipping_label_sequence_id: true,
  prefix: true,
})

// shipping-label-sequence.mock.ts
export function mockShippingLabelSequence(
  overrides: Partial<z.infer<typeof shippingLabelSequenceSchema>> = {},
): ShippingLabelSequence {
  return new ShippingLabelSequence({ shipping_label_sequence_id: generateId('sls'), prefix: 'LBL', last_number: 214, /* … */ ...overrides })
}

// shipping-label-sequence.event.ts — <domain>.<entity>_<fact>, the entity in full (EVT-1)
export const ShippingLabelSequencePrefixChanged = defineEvent(
  'shipping.shipping_label_sequence_prefix_changed',
  shippingLabelSequenceEventSchema,
)

// database.tables.ts
export const shippingTables = defineDatabaseTables(databaseSchema, {
  shipping_label_sequence: { entity: ShippingLabelSequence },
})
```

**The contract** —
`apps/api/src/controllers/console/shipping/shipping-label-sequence/shipping-label-sequence.controller.contract.ts`.
The resource is a collection, named in kebab-case plural, with the id in the
path. That holds even with one row per organization: the list answers the
caller's one row. The id in the path is the row's key as
`turystack-modeling-pattern` › `TAB-2` names it,
`{shipping_label_sequence_id}`, because the Design's state finds the row by the
parameter's name (`turystack-architecture-pattern` › `ARC-CTR-15`):

```typescript
export const shippingLabelSequenceItem = shippingLabelSequenceSchema
  .pick({ shipping_label_sequence_id: true, prefix: true, last_number: true })
  .meta({ id: 'ShippingLabelSequence' })

export const changeShippingLabelSequencePrefixBody = shippingLabelSequenceSchema
  .pick({ prefix: true })
  .strict()

export const shippingLabelSequenceConsoleRoutes = [
  defineRoute({
    audience: 'console',
    method: 'GET',
    operationId: 'listShippingLabelSequences',
    path: 'shipping-label-sequences',
    response: PaginatedResponseSchema(shippingLabelSequenceItem),
    summary: 'List shipping label sequences',
    tag: 'ShippingLabelSequence',
    // kind, mocks…
  }),
  defineRoute({
    audience: 'console',
    method: 'GET',
    operationId: 'getShippingLabelSequence',
    path: 'shipping-label-sequences/{shipping_label_sequence_id}',
    response: shippingLabelSequenceItem,
    summary: 'Get the shipping label sequence',
    tag: 'ShippingLabelSequence',
  }),
  defineRoute({
    audience: 'console',
    body: changeShippingLabelSequencePrefixBody,
    method: 'PATCH',
    operationId: 'changeShippingLabelSequencePrefix',
    path: 'shipping-label-sequences/{shipping_label_sequence_id}',
    response: shippingLabelSequenceItem,
    summary: 'Change the label prefix',
    tag: 'ShippingLabelSequence',
  }),
]
```

The three routes, as the API serves them:

```text
GET    /api/v1/console/shipping-label-sequences                                  listShippingLabelSequences
GET    /api/v1/console/shipping-label-sequences/{shipping_label_sequence_id}     getShippingLabelSequence
PATCH  /api/v1/console/shipping-label-sequences/{shipping_label_sequence_id}     changeShippingLabelSequencePrefix
```

**The permission.** The three routes keep the key the permission catalogue
documents, `console:shipping_label.update_prefix`. Renaming the entity never
renames a permission key, because a role already holds it
(`turystack-modeling-pattern` › `IAM-5`).

Each place, wrong and right:

| Place | ❌ | ✅ |
| --- | --- | --- |
| Entity folder (`PRJ-4`) | `entities/label-sequence/` | `entities/shipping-label-sequence/` |
| Class, mock (`PRJ-4`) | `LabelSequence`, `mockLabelSequence` | `ShippingLabelSequence`, `mockShippingLabelSequence` |
| Constant (`PRJ-4`, `PRJ-12`) | `LABEL_SEQUENCE_NUMBER_DIGITS` | `SHIPPING_LABEL_SEQUENCE_NUMBER_DIGITS` |
| Schema, closed set, type (`SCH-5`) | `labelSequenceSchema`, `LabelSequencePrefix` | `shippingLabelSequenceSchema`, `ShippingLabelSequencePrefix` |
| Contract name (`SCH-5`) | `.meta({ id: 'LabelSequence' })` | `.meta({ id: 'ShippingLabelSequence' })` |
| Use-case context (`PRJ-5`) | `use-cases/label-sequence/change-label-sequence-prefix/` | `use-cases/shipping-label-sequence/change-shipping-label-sequence-prefix/` |
| Controller folder (`CTL-10`) | `controllers/console/shipping/label-sequence/` | `controllers/console/shipping/shipping-label-sequence/` |
| Table key, foreign key (`TAB-2`) | `label_sequence_id` | `shipping_label_sequence_id` |
| Route resource (`CTL-7`) | `GET label-sequence`, `GET label-sequences/{label_sequence_id}`, `GET shipping-label-sequences/{label_sequence_id}` | `GET shipping-label-sequences/{shipping_label_sequence_id}` |
| `operationId`, export (`CTL-15`) | `getLabelSequence`, `labelSequenceConsoleRoutes` | `getShippingLabelSequence`, `shippingLabelSequenceConsoleRoutes` |
| Event (`EVT-1`) | `shipping.label_prefix_updated`, `shipping.label_sequence_prefix_changed` | `shipping.shipping_label_sequence_prefix_changed` |
| Table (`TAB-19`) | `shipping_shipping_label_sequence`, `shipping_sequence` | `shipping_label_sequence` |
| Permission key (`IAM-5`) | — | `console:shipping_label.update_prefix`, unchanged |

The same holds for an entity whose context is another aggregate.
`ProductPrice`, in `billing-catalog`, is `entities/product-price/`,
`productPriceSchema`, `controllers/console/billing-catalog/product-price/`,
`product-prices/{product_price_id}`, `listProductPrices` and
`billing_catalog.product_price_archived`; its table is
`billing_catalog_product_price`, keyed by `product_price_id`, and a
subscription's foreign keys are `product_price_id` and
`scheduled_product_price_id`. A table still on an older name
(`billing_catalog_price`, `price_id`) is renamed to these, never served under
it: `product-prices/{price_id}` is a finding of `gate:contract-entity-name`,
and `price_id` one of `gate:model-key-naming`.

### Dependency injection

- Global lib → service/token provided by the lib itself.
- Swappable adapter → a port (interface + `Symbol`) in the domain's `ports/`,
  bound to its adapter by the domain's module; the adapter's options come from
  that module, never from `ConfigService` or `process.env`.
- Use-case → class.
- Controller/handler → use-case or orchestrator.
- Use-case → its context's repository (`@InjectRepository('t')` +
  `Repository<'t'>`, `UC-8`), lib services — `PublisherService`,
  `ConfigService` — and a port of its domain, by its `Symbol`. Never an adapter
  class or anything under `adapters/`, never a use-case, never another context's repository,
  never anything that delivers a notification itself — it sends its topic
  with `notificationService.send`, never awaited (`EVT-4`, `EVT-10`).
- Orchestrator → use-cases of its own domain; a flow → any domain's operations
  and steps (`ARC-LAY-9`). A compensated one creates `new Saga(name)` of `@turystack/saga` per
  execution — a class, not an injected provider. Never a repository or an
  adapter.

Use package/alias imports; never a relative path crossing a domain. Lint, format
and TypeScript rules come from `@turystack/backend-config` — including import
ordering. A local `biome.json`/`tsconfig.json` extends it and never redefines
its rules (`PRJ-L1`).

### The library that answers a need

Which library answers a need, when it is mandatory and when a person is asked
first is one catalogue: `turystack-harness` › `HRN-53`, in its `06-catalog.md`.
Open it before writing infrastructure by hand (`ARC-LAY-8`). This skill decides
**where the code belongs** and which call of the library it makes, in the
section of the subject:

| The subject | Where |
|---|---|
| A race, a rule that counts rows, a sequence, a run that must not overlap, a slow read | `05-repositories.md` › *Row lock*, *Advisory lock*, *A slow read* |
| A request or a message that repeats | `15-idempotency.md`; `08-background-handlers.md` › *Every delivery runs once* |
| Several writes in one operation, and undoing one | `04-use-cases.md` |
| An event, a notification, what the audit trail records | `09-events.md` |
| Sign-in, permission, a limit | `11-security.md` |
| A call that leaves the process | `14-resilience.md`, `07-adapters.md` |
| What is recorded and measured | `13-telemetry.md` |
| Search · import and export · files | `16-search.md` · `turystack-modeling-pattern`, its data transfer model · `17-storage.md` |
| Money, durations, days | *PRJ-12* above, `02-schemas.md` |

An integration with no library in the catalogue sits behind a port of the domain
that needs it, its adapter in that same domain (`ARC-LAY-8`, `ADP-L1`) — see
`07-adapters.md`.

### ❌ Never do

- `[ARC-TOP-4]` Create empty folders to represent layers.
- `[ARC-LAY-8]` Create `src/infrastructure/cache` or any adapter wrapping a Turystack lib.
- `[ADP-L1]` Create `apps/api/src/adapters/`, an adapter in a package, or `domains/<domain>/src/support/ports/` — the port is the domain's `src/ports/<name>/` (`<name>.port.ts` + `<name>.types.ts`), its adapter the domain's `src/adapters/<name>/`; a port flat in `ports/` (`ports/<name>.port.ts`) is off its place too.
- `[ARC-LAY-2]` Import from `adapters/` in a use-case or an orchestrator, or from a domain's `adapters/` in an app — inject the port's `Symbol`; the app passes configuration to the domain's module.
- `[ARC-LAY-7]` Use `src/support` as a generic destination for ownerless code.
- `[PRJ-2]` Create `OrderModule` just to re-export the domain's providers, or register a global lib a second time inside a domain. A domain module that receives its adapters' options and binds them to its ports is not that: it exports the port tokens, never the use-cases (`07-adapters.md`).
- `[PRJ-3]` Put a schema, a migration, an entity or a use case inside a delivery app.
- `[PRJ-23]` List controllers or write `DatabaseModule.register(…)` in `app.module.ts`, keep `modules/sales-domain.module.ts` or `contract/counts.ts` flat, or add `contract/helpers/` — they go to `modules/audiences/`, `modules/platform/`, `modules/domains/sales.module.ts`, `contract/fields/counts.ts`, and to the folder of what each helper is.
- `[PRJ-23]` Write the words of an e-mail in `apps/api/src/i18n/en/iam/index.ts` — nobody reads them there: they go to `apps/workers/src/i18n/`, in every locale the web apps have.
- `[PRJ-23]` Put `counts.test.ts` in `contract/tests/sales/` while `counts.ts` is in `contract/fields/` — it sits beside its file.
- `[PRJ-24]` Ignore `.env.*` without `!.env.example` — the example never leaves the machine of who wrote it.
- `[ARC-TOP-6]` Read `process.env` in a controller, use-case, adapter or `main.ts`.
- `[ARC-TOP-8]` Hand-write `DATABASE_URL: z.string().url()` in `config.schema.ts`, or name a lib's variable your own way (`STORAGE_BUCKET`, `JWT_SECRET`) — take it with `envSchema(...)`.
- `[PRJ-1]` Have an entity import `@turystack/nestjs-database`, or the table registration import a use-case.
- `[REP-1]` Add `<aggregate>.repository.ts` — the table's repository is the library's.
- `[ARC-LAY-9]` Import a use-case from inside `use-cases/`, or an orchestrator from inside `orchestrators/`.
- `[ARC-LAY-4]` Import another domain's use-case or orchestrator anywhere in a domain — the operation that needs both is a flow of `domains/~orchestration`.
- `[PRJ-11]` Inject a use-case in a class of `support/` — it is an orchestrator, a flow or a step without the name.
- `[PRJ-19]` Write `formatInTimeZone`, `Intl.DateTimeFormat` or `+ 24 * 60 * 60 * 1000` to find where a day starts, or keep a `<domain>.day.ts` — `dayInZone(now, store.time_zone)` of `@turystack/units` answers it.
- `[PRJ-4]` Keep one `<domain>.types.ts` for a domain that holds several aggregates, or put an aggregate's files (`order.schema.ts`, `order.entity.ts`…) at the root of `src/` instead of `entities/order/` — one aggregate included.
- `[PRJ-6]` Keep a `*.schema.ts` under `domains/` that is not an aggregate's entity schema, a `*.schemas.ts` beside a controller, a domain import of the API, or a `packages/contract`.
- `[PRJ-4]` Publish a `UserRecord` beside the `User` entity — infer the row where it is used.
- `[PRJ-4]` Name a weak entity without its context — `entities/label-sequence/`, `class LabelSequence`, `mockLabelSequence`, `export const LABEL_SEQUENCE_NUMBER_DIGITS`, `entities/social-identity/`, `entities/preference/` — or a strong aggregate with its domain (`CatalogProduct`, `ShippingShipment`). ✅ `entities/shipping-label-sequence/` with `ShippingLabelSequence`, `shippingLabelSequenceSchema`, `mockShippingLabelSequence`, `SHIPPING_LABEL_SEQUENCE_NUMBER_DIGITS` (table `shipping_label_sequence` and key `console:shipping_label.update_prefix` unchanged); `entities/product/` with `Product`.
- `[PRJ-5]` Put an operation's input schema in the aggregate's schema file, or leave an operation without its barrel.
- `[PRJ-5]` File an operation straight under `use-cases/` or `orchestrators/` (`use-cases/sign-up/`) instead of under its context (`use-cases/user/create-user/`).
- `[PRJ-11]` Keep `support/iam.related.ts`, `support/iam.sessions.ts` or any `function issueCode(otpRepository: Repository<'otp'>, …)` — a function over a repository is a use-case of its context, a rule over state is its entity's.
- `[PRJ-12]` Write `export const MAX_OTP_ATTEMPTS = 5` in a use-case, a support file or the entity — it goes to `otp.constants.ts`.
- `[PRJ-18]` Keep `ORDER_CANCELLATION_POLICY_ENVIRONMENT_SEEDS`, `SYSTEM_ROLES: RoleSeed[]` or `PLATFORM_TERM_BODIES` in an entity's `*.constants.ts`, or seed an i18n field with one language (`name: 'Owner'`) and leave the rest to the translator — the rows go to `support/<domain>.seed.data.ts`, every text in every content locale through `I18nService.writeCuratedTexts`.
- `[PRJ-12]` Write `export const OTP_LIFETIME = 10 * 60 * 1000` or `ttl: 86_400` — it is `minutes(10)` or `toWholeSeconds(days(1))` from `@turystack/units`, so the unit is in the name.
- `[PRJ-13]` Write a JSDoc block above a use-case, a controller or an entity, or a comment such as `// UC-8: one repository` — the code says what, a one-line comment only why, and a law id never.
- `[PRJ-14]` Put `@Route(…)` on the line right after the constructor's `) {}`, or two import groups with no blank line between them.
- `[PRJ-15]` Build an e-mail with `createElement('p', null, t(…))` in a `.ts`, or declare several templates in one `iam.emails.ts` — each is its own `domains/<domain>/src/notifications/emails/<name>.email.tsx`, in JSX, with its render test.
- `[PRJ-15]` Keep the templates in a shared package (`packages/messaging-templates`) or in `domains/<domain>/src/emails/` — they live beside the topics that use them, in `domains/<domain>/src/notifications/emails/` and `…/whatsapp/`.
- `[PRJ-15]` Store an alert (an `alert` table, an "alert opened"/"alert resolved" event, a row kept until resolved) or create a `notification` domain — an alert is a kind in `notifications/alerts/<name>.alert.ts`, calculated when read by the domain's one source in `<domain>.alerts.ts`; the inbox tables are the lib's.
- `[PRJ-15]` Import another domain's topic or template (`@acme/iam/notifications/…`) — a domain sends its own topics; one that has something to say declares its topic in its own `notifications/`.
- `[PRJ-16]` Put a workers handler in `src/handlers/`, in a folder of its own (`process-payment/`), under a domain folder no package of `domains/` answers to, or straight in the domain's folder beside its `consumers/` and `schedulers/` — or give it a `*.handler.test.ts`: it is `src/domains/<domain>/consumers/<name>.handler.ts` or `…/schedulers/<name>.handler.ts`, proved by its E2E.
- `[PRJ-17]` Name a handler with every word of its rule — `cancel-unpaid-pending-orders.handler.ts` (28), `checkout-session-expiration.handler.ts` (27) — or leave a package of `domains/` without its code in `turystack.domainCodes`: the name is the intent in at most 25 characters (`cancel-unpaid-orders.handler.ts`, `expire-checkout-sessions.handler.ts`), and the code the domain's rule id prefix (`ord`, `bil`).
- `[PRJ-7]` Write `if (!(await this.otpService.verifyCode(input.code)))` — name the value first.
- `[PRJ-8]` Inject `private readonly user: Repository<'user'>` or `private readonly clock: ClockService`; name a variable `tx`, `ctx`, `req`, `res`, `err`, `e`, `i` or `opts`.
- `[PRJ-20]` Write `const product_limit = await …`, `(user_id: string) => …`, `const { store_id } = order`, `const { store_id: storeId } = order` or `const { partner_id: partnerId, ...review } = input` — it is `productLimit`, `userId`, `order.store_id` and `omit(input, ['partner_id'])`.
- `[PRJ-21]` Write `const saved = await this.productRepository.update(product)`, `const order = await this.createOrderUseCase.execute(input)`, `const active = await this.productRepository.count(…)` or `const dirty = product.isDirty()` — it is `productPublished`, `orderCreated`, `activeProducts` and `productDirty`.
- `[PRJ-22]` Write `[...new Set(ids)]`, `parts.filter((part) => part !== null)`, `new Map(rows.map((row) => [row.id, row]))` or a `groupBy` of your own — it is `unique`, `compact`, `keyBy` and `groupBy` of `@turystack/utils`.
- `[PRJ-9]` Keep `src/test/vitest.setup.ts` or a setup under `src/` — the config goes to the package root, a domain's test helper to `src/support/test/`, the API's E2E helper to `e2e/support/` (`TST-18`).
- `[PRJ-10]` Write `` `${project} is healthy` `` with the lowercase slug in a sentence.
- `[PRJ-L1]` Redefine lint/format/TypeScript rules locally instead of extending `@turystack/backend-config`.

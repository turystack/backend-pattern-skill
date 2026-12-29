# Events

**Concept.** Event-driven: the emitter announces that **something happened** (a fact in the past) and does not know who reacts; reactors subscribe. It decouples the side effect from the main flow. In-process (synchronous to the process) or distributed (broker).

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack · Drizzle · Zod. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-backend-pattern` › *How
> a section is written*.

---

**Rules defined here:** `EVT-1` · `EVT-3` · `EVT-4` · `EVT-5` · `EVT-6` ·
`EVT-7` · `EVT-8` · `EVT-9` · `EVT-10` · `EVT-11` · `EVT-12` · `EVT-13` · `EVT-14` · `EVT-15` · `EVT-16` · `EVT-17` — the law is the
*Invariants* table below; every ❌ item cites the id it violates.

**Retired ids:** `EVT-2` — retired, not renumbered. A review or commit citing
one points at a rule that no longer exists; the number is never reused.

## 🌐 Generic pattern (portable — stack-independent)

**EVT-1 — event naming.**

Name in the `<domain>.<entity>_<past>` format — it announces an accomplished fact, not an intention. The verb is the operation's, from the verb table (`04-use-cases.md` › *Naming*), in the past: `Create` → `created`, `Update` → `updated`, `Change<Entity><Attribute>` → `<attribute>_changed`, `Delete` → `deleted`, a domain verb → its participle (`Revoke` → `revoked`, `Lock` → `locked`). Examples: `iam.role_created`, `iam.invitation_revoked`, `iam.membership_role_changed`, `billing.invoice_voided`. The `<entity>` is the entity's whole name in `snake_case`, and a weak entity's carries its context (`turystack-modeling-pattern` › `TAB-19`), even when that context repeats the domain: `shipping.shipping_label_sequence_prefix_changed`, `notification.notification_preference_updated`, `billing_catalog.product_price_archived` — never `shipping.label_sequence_prefix_changed`, `shipping.label_prefix_updated` or `notification.preference_updated`. The constant is its PascalCase, `ShippingLabelSequencePrefixChanged`. **[EVT-1]**

**ARC-CON-5 — emit only after success; never before.**

The event is emitted **after** the main operation finishes successfully (persist, computation, etc.). Emitting before success is a false positive: reactors react to something that may not have happened. **[ARC-CON-5]**

**EVT-3 — the use-case is the publisher; every mutation emits.**

Events are the application layer's responsibility: the publisher is the **use-case**, always fire-and-forget — **never** `await`. Controllers, repositories and others do not emit. Every use-case that **mutates** state or performs a **business action** (`create`/`update`/`delete`/`accept`/`cancel`/`markAs`…) **must** emit an event after success — by default, it is a rule, not an option. A read use-case (`get`/`list`) does **not** emit. **[EVT-3]**

Every action of the product — each custom method, each delete, each create and edit — is one state change and one event, named for it (`billing.invoice_voided`; a status change is never published as a generic update carrying a `status`), declared with `defineEvent` beside its entity. Its effects (the audit row, the search index, a notification) are consumers of that event (`EVT-4`), so an action with no event is an action nothing can react to without editing the use-case. A use-case that writes through its repository and calls no `publish` is a finding (`EVT-9`), the batch cascade of a parent's deletion being the one exception. **[EVT-3]**

**EVT-9 — every write publishes, after the outermost commit.**

A use-case or orchestrator that writes through a repository publishes its event, even when nothing consumes it yet: whoever needs the fact later already has it. The publish is written right after the write, where the fact belongs, and the publisher defers it to the **outermost** commit — an orchestrator wrapping several use-cases publishes nothing until its own transaction commits — and drops it on a rollback. **[EVT-9]**

**EVT-9, the one exception — the cascade of a parent's deletion publishes nothing per row.**

When a parent is deleted (`iam.organization_deleted`), its `<domain>.<entity>_deleted` event is the fact. Each domain holding rows under that parent reacts in its consumer and takes them out of operation with **one batch write per table** — `updateMany` or `softDeleteMany` filtered by the parent's key and by the live state — all inside one transaction (an orchestrator with `@Transactional()` over one use-case per table, so a failure in the middle leaves nothing half-done), and publishes **no event per row**: the parent's event already says what happened, and a row-by-row event would repeat one fact N times on the bus for one click. The filter on the live state (`status <> 'ended'`, live rows only) makes a redelivery match nothing and change nothing. Whoever needs the outcome reacts to the parent's event, not to the rows. The exception is mechanical, not a judgement: the operation writes only through `updateMany`, `softDeleteMany` or `deleteMany`, and every class that injects it is a handler whose `@Handler` subscribes only to `…Deleted` events (never `…Undeleted`) — directly, or through an orchestrator that only such handlers inject. A batch reachable from a controller or from any other handler, or one that also writes a single row, publishes like every other write. **[EVT-9]**

**EVT-13 — an event announces a real state change; an update that changed nothing announces nothing.**

An update is measured, not assumed. The entity knows what changed since it was loaded (`06-entities.md` › `ENT-10`): the use-case applies the edit, asks the entity whether anything changed, and stops there when nothing did — no write, no event, the entity returned as it is. When something did, it takes the changes from the entity — each field with its value `before` and `after` — **before** the write, writes, and publishes the update with those changes. The changes are never built by hand from the input, which would announce a field the request repeated with the value it already had. A write whose only data is `updated_at` changes nothing a consumer could act on either, so no event announces it and no use-case makes such a write to hold a row (`REP-11`). **[EVT-13]**

**EVT-4 — a side effect is a reaction, never a direct call.**

The emitter neither injects nor calls the service responsible for the side effect (audit, search index, translation, another domain's step). Injecting another domain's service inside a use-case couples the two — any change to it propagates into the domain. The side effect **reacts** to the event; the emitter does not know who reacts.

A notification — the in-app inbox, an e-mail, a WhatsApp message, a push — is the one side effect a use-case asks for by name, and it still never delivers: `this.notificationService.send(topic, { identifier, payload, … })` (`@turystack/nestjs-notifications`) validates the payload against the topic on the spot and publishes `NotificationRequested` (`turystack.notification.requested`), never awaited — it returns nothing. Inside the use-case's `@Transactional()` the event rides the outbox and leaves after the outermost commit like every event, so a rollback sends nothing. There is no reaction template and no topic answering a domain event: the operation that holds the fact sends its topic, right after its write. On a stage the bus hands it to one queue (with its DLQ): the workers' `SendNotificationHandler` (`notifications/`, the library's `NotificationHandler`) resolves the recipients as the topic declares them (`EVT-17`), applies their preferences (a `mandatory` topic ignores them), records the inbox row and delivers each channel once per key. The project writes the topics and the templates: a topic is `domains/<domain>/src/notifications/<name>.topic.ts` (`defineTopic`: `id` `<domain>.<name>`, `category`, `audience?`, `mandatory`, `recipients`, `notifyActor?`, the `payload` schema, the `channels` it goes out on — a channel left out is never sent), listed by `domains/<domain>/src/notifications/<domain>.topics.ts` for the apps' `NotificationsModule.forRoot({ topics })`; its e-mail and WhatsApp templates live beside it, in the same domain (`PRJ-15`) — `domains/<domain>/src/notifications/emails/<name>.email.tsx` (`defineEmail`) and `domains/<domain>/src/notifications/whatsapp/<name>.whatsapp.ts` (`defineWhatsApp`; a sign-in code is `defineWhatsAppAuthentication`, Meta's authentication category with its copy-code button) — and only the topic imports them; no shared templates package, and no domain imports another domain's topics or templates. There is no sender port in front of the library (`ARC-LAY-8`), and nothing delivers inline in a request (`EVT-10`). WhatsApp delivery is `WHATSAPP_DELIVERY`: `local` (the default) never calls Meta and keeps each message in the local inbox (`WhatsAppOutbox`), `meta` sends through the Cloud API; push is `PUSH_DELIVERY` (`local` by default, `live` through APNs and FCM). E-mail leaves through SES (or SMTP) with `EMAIL_FROM`: Floci's SES on a developer machine, read at `/_aws/ses`, AWS's on a stage; with no address the messages stay in memory (`EmailOutbox`), for unit tests only. Realtime goes through AppSync Events with `REALTIME_EVENTS_ENDPOINT`, and to the local outbox without it. The words come from `@turystack/nestjs-i18n`, in the person's locale. The lib only sends: Meta's delivery statuses are not received. It is the one lib that tells a person something, so a project never adds a second sender beside it; WhatsApp, push and realtime each wait for a person's ok (`turystack-harness` › `HRN-54`). **[EVT-4]**

**EVT-14 — every e-mail wears the brand.** A template renders only its body: a title (`EmailHeading`), paragraphs (`EmailText`, `tone="muted"` for a note; a name in bold through `t.rich(…, { strong: (chunks) => <EmailStrong>{chunks}</EmailStrong> })`), the code (`EmailCode`) or the call to action (`EmailButton`), and an optional `preview`. `NotificationsModule.forRoot({ email: { layout } })` wraps it in the layout of `@turystack/nestjs-notifications` — a light page, a white rounded card, the brand's name (or its PNG logo), a divider, "Equipe <Brand>" and the "do not reply" line — styled by Tailwind into inline styles in the brand's hex colours. `layout.brand` is `emailBrand()` from the brand package (`ARC-TOP-11`); a `logo` is optional, a PNG at an absolute URL because an inbox has no origin. `layout.stage` is `STAGE`: on every stage but `prd` a yellow banner across the top says the message is a test — "Ambiente de teste (DEV): este e-mail não é um comunicado real da <Brand>." — so a test e-mail never passes for a real one. The layout's words are the app's (`email.layout.*` in every locale), and they never spell the name: "Equipe {brand}", filled from `layout.brand.name` — a template's own copy that names the product takes `{brand}` the same way, from `emailBrand(…).name` (`ARC-TOP-11`). **[EVT-14]**

**EVT-10 — nothing delivers a notification inside a request.** `notificationService.send` is never awaited — it returns nothing, and the worker delivers after the commit — and a request never imports the lib's `/testing` deliverers (`createNotificationsTestingModule`, its `channels.send`), which render and deliver inside the call, before the commit, lost with the request when the provider is down. Only a test uses them. **[EVT-10]**

**EVT-11 — an operation notifies through `notificationService.send(topic, …)`.** It imports its topic, never a template (the topic names its templates), and it never renders, delivers or talks to the mail provider, Meta, APNs or FCM itself. **[EVT-11]**

**EVT-12 — the notification path is deployed.** A project that sends notifications declares `workers({ app })` in `infra/infra.ts`, and that app holds the one `eventbridge-sqs` handler on `NotificationRequested`: `notifications/send-notification.handler.ts`, `class SendNotificationHandler extends NotificationHandler {}` (domain code `ntf`) — the rule, the queue, the DLQ and the consumer are generated from it. A project with realtime declares `realtime({ authorizer: { bundle } })` too, and its workers app bundles `createRealtimeAuthorizer(…)` as that bundle's `handler`. **[EVT-12]**

**ARC-CON-13 — an event and a consumer only for a reason.** Every write publishes its event (`EVT-3`), but the **work** moves to a consumer only when another domain reacts to the fact, when the effect is external and slow or retried and the person does not wait on it (the e-mail, a translation, the search index), or when one fact fans out to a batch (a scheduler's work messages). The rest runs in the operation: a result the answer depends on, a step of the same domain, what the person expects done. A provider's customer a payment needs is created by the use-case that needs it, synchronously and idempotently — a fixed idempotency key and the product's id in the provider's metadata — never by a chain `organization_created → buyer_created → create the customer` with a routine that retries it; the default workspace of a new organization is a step of the orchestrator that creates it, never a consumer of `organization_created`. **[ARC-CON-13]**

**EVT-15 — a consumer filters in the bus, on a field the event guarantees.** A consumer that reacts to only some events of a type — only the label purchases among the paid invoices — declares the filter on its subscription, so the bus drops what does not match: it never reaches the queue, the function or the bill, and the consumer's code holds no `if (…) return` that skips a delivery it was never meant to get. The filter reads a **business field** of the payload — a closed-set value the fact carries (`intent`, `kind`), never a field that may be `null`, where "absent" and "not this one" would read the same. And the event's schema states what the event guarantees: a field every publish of the fact carries is declared required and non-nullable, so neither the filter nor the consumer guards a `null` that cannot happen — a `if (input.user_id === null) return` in a consumer is a contract that said less than the fact. **[EVT-15]**

**EVT-5 — reactor named after the intent, not after the event.**

The handler is not called `onOrderCancelled` (the event's name) — it is called `releaseStock` (the intent of what it does). Naming by event creates "do-everything" handlers that pile up responsibilities. Naming by intent forces one handler per responsibility. **[EVT-5]**

**EVT-6 — payload: full entity at low volume; minimal at high volume; what the template needs for e-mail.**

Three forms; **always question which one to use**:

- **Low volume (default)** → emit the **full entity**; **zero-IO** handler (everything is in the payload, no extra query).
- **High volume** → the **minimum** payload (ids/keys) to keep the bus light; the handler loads whatever it needs.
- **A notification** (`notificationService.send`) → its `payload` is whatever the topic's channels need to render — the code a sign-in just minted, the invitation link, the names to show — copied at the moment of `send`, so the worker never queries the domain to render it.

The handler **never** runs an extra query when it could have received the data in the payload (simple case). **[EVT-6]**

**EVT-7 — envelope with a mandatory `identifier`, derived from the fact.**

The payload **always** includes `identifier` — the event's idempotency key. Consumers use `identifier` + `eventType` for automatic dedup, so the key must name the **fact**, not the publish: the same fact always gives the same `identifier` (a retried use-case, a replayed request, a scheduler that runs twice over the same row), and two different facts never share one. The event says how it is built, once, beside its schema — `defineEvent(name, schema, { identifier: (role) => [role.role_id, role.updated_at] })` — and the publisher fills it; the use-case passes it only when it depends on more than the payload. Either way it comes from data the action persisted — the parts that make sense for that action's business rule — and is **never** generated at publish time: no `uuidv7()`, no `randomUUID()`, no `Date.now()`, no `new Date()`, no clock read. A random key makes a retry a second fact; a clock read at publish time is not the fact's.

| Action kind | Parts of the `identifier` | Example |
|---|---|---|
| Create | the id of the row the action created | `role_id` |
| Update (repeatable) | the row id + a persisted per-row value that strictly increases on every write: a `version` counter when the entity has one, otherwise `updated_at`, which the persistence library stamps strictly increasing per row on every write (`REP-12`). When the change does not write the root row (only child rows change), the use-case still moves the root's version — `update(root, { touch: true })` — otherwise the key repeats the previous update's and the consumer drops a real change | `role_id` + `updated_at` |
| Delete / archive | the row id + the row version the delete wrote (`updated_at`, kept strictly increasing — a soft delete is an update); the literal `deleted` only when the row can never be restored. Not `deleted_at`: nullable in the type and truncated like any timestamp | `workspace_id` + `updated_at` |
| One-time transition (can never happen again on that row) | the row id + the transition | `invoice_id` + `paid`, `invitation_id` + `revoked` — a transition that can recur (expired then reopened, suspended then reactivated) is a repeatable update: row id + `updated_at` |
| Repeatable request (an OTP sent) | the id of the row the request created — never the requester's id, which repeats | `otp_id` |
| Scheduler work message | the row id + the window or period the run covers | `subscription_id` + `invoice_line_id`; `warehouse_id` + the local date |
| External webhook | the id of the row that stored the notification; when the fallback asks again, + the row's `attempts` (`ARC-DEL-10`) | `billing_webhook_id`; `billing_webhook_id` + `8` |
| Bulk write (`updateMany`, `softDeleteMany`) | one event per row, each with its row's recipe above | — |
| Notification (`notificationService.send`) | the sending scenario's own fact, unique for that scenario — the library never makes one up: it keys the inbox row `<topic>:<user_id>:<identifier>` and each delivery `<channel>:<topic>:<recipient>:<identifier>` | sign-in code by e-mail and WhatsApp: `otp_id` — one topic, the channel tells the two deliveries apart; welcome e-mail: the user's e-mail address (`eventIdentifier(user.email)`, one per address — deduplicated within the consumer's window, 7 days; never again after it needs a row of the app's own); sign-in code: `otp_id`; invitation sent or resent: `invitation_id` + the persisted `updated_at` (a resend is a new fact); e-mail change confirmation code: the change request's or OTP's id; the "your e-mail changed" notice: `user_id` + the `updated_at` the change wrote (one `send` to both addresses — the recipient is already in each delivery's key) |

Precision is part of the recipe. A `timestamptz` holds microseconds and a JavaScript `Date` holds milliseconds, so two writes to the same row inside one millisecond read back as the same instant, and the second event would be dropped as a duplicate. A timestamp is a valid part only when the row keeps it **strictly increasing at millisecond precision** (stamped on the row by the write, at least one millisecond past the previous value) — then the `Date` the write returns is exactly the persisted value. `@turystack/nestjs-database` stamps `updated_at` that way on every write of a table that has it, so the project adds no trigger and writes no `updated_at` itself (`REP-12`). Otherwise use a `version` counter, or the timestamp read as text with its microseconds. A column nothing maintains (an `updated_at` only the insert wrote) is not a version: every later update would carry the same key.

**The notification identifier.** Each sending scenario declares its own `identifier` by the notification row above, and the worker keys everything from it — the inbox row `<topic>:<user_id>:<identifier>`, each delivery `<channel>:<topic>:<recipient>:<identifier>`; the topic, the channel and the recipient already tell the deliveries of one fact apart, so a single `send` to two addresses or two people needs nothing more in the identifier. Not the event's identifier by habit: `InvitationCreated` is keyed `invitation_id`, the invitation notification `invitation_id` + `updated_at`, so a resend notifies again. The same law as the event's: built from persisted data with `eventIdentifier(...)`, never `randomUUID()` or a clock — `gate:event-identifier-from-fact` judges the input's `identifier` of every `notificationService.send` too.

Everything beside `identifier` is the entity itself: `publish` takes the whole row and sends only what the event's schema declares, at any depth, so no use-case picks fields for it. The payload carries the entity's own field names unchanged — `snake_case`, spelled exactly as the schema and the table spell them (`SCH-3`). A consumer reads the same keys it would read off the row, and the bus is not a place to re-case a name. **[EVT-7]**

**EVT-8 — reactor in a different component from the emitter.**

A use-case never listens to its own event. The reactor is always another component (another module, another handler). **[EVT-8]**

**EVT-16 — the publisher fills who acted and when.**

An event whose schema declares `actor` or `occurred_at` gets both from the publisher: the actor from the operation's context, the instant from the app's clock. A use-case that assembles them repeats the library, and thirteen domains each keep their own copy of the same function. It writes one only when it knows better — a webhook passes the provider as the actor and the instant the provider states. **[EVT-16]**

**EVT-17 — who is notified is the topic's, not the use-case's.**

A topic declares its `recipients` in one of three forms, and the form decides what `send` takes:

| `recipients` | Who | `send` takes |
|---|---|---|
| `'team'`, with `permission` | who works at the organization or the workspace and holds that key | `organization_id` and/or `workspace_id` |
| a group (`defineNotificationRecipients`) | who a resolver of the domain answers for the group's input — the customers waiting at a warehouse, the members of a store | `recipients_input` |
| `'listed'` | the people the fact itself fixes, or a contact without an account | `recipient_user_ids`, `recipient_contacts` |

A team and a group are resolved in the worker, after the commit: the use-case reads nobody, and its transaction holds nothing while people are read. A list belongs to the use-case only when the fact fixes it — the one person a code goes to, whoever was in the event at the moment it was cancelled. `notifyActor: false` leaves out whoever caused it. **[EVT-17]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| EVT-1 | Name `<domain>.<entity>_<past>`, the verb of the operation in the past; announces an accomplished fact; `<entity>` is the entity's whole name, a weak entity's with its context (`shipping.shipping_label_sequence_prefix_changed`, `turystack-modeling-pattern` › `TAB-19`) | constitutional | `gate:event-name-shape` · `manual` | Scenarios 1–2 / ❌ |
| EVT-3 | The publisher is the use-case (fire-and-forget, never await); every mutation emits — every action of the product publishes its own event; reads do not emit | constitutional | `grit:no-await-publish` | (see 04-use-cases ARC-CON-1) |
| EVT-4 | Side effect is a reaction via event; the emitter never injects another domain's side-effect service. Every notification — in-app, e-mail, WhatsApp, push, code and invitation included — is `notificationService.send(topic, …)` in the use-case, never awaited → `NotificationRequested` after the commit → one queue → the workers' `NotificationHandler`; no reaction template, no topic answering a domain event | constitutional | `manual` | Scenario 3 / ❌ |
| EVT-5 | Reactor named after the intent (`releaseStock`), never after the event (`onXxxCreated`) | constitutional | `manual` | Scenario 3 / ❌ |
| EVT-6 | Payload: full entity at low volume (zero-IO handler); minimal (ids) at high volume; for a notification, what its topic's channels need to render, copied at `send` | constitutional | `manual` | Scenarios 1–2 / ❌ |
| EVT-7 | Payload always carries `identifier` (idempotencyKey), derived from the fact by the publishing operation — the row the action created, the row id plus its strictly increasing version (an update or a soft delete), its transition, the window a scheduler covers, the provider's event id — never `uuidv7()`/`randomUUID()`/a clock read at publish time; consumers use `identifier` + `eventType` for dedup. A notification's `identifier` (`notificationService.send`) is the sending scenario's fact, never made up; the worker keys the inbox row `<topic>:<user_id>:<identifier>` and each delivery `<channel>:<topic>:<recipient>:<identifier>` | constitutional | `gate:event-identifier` · `gate:event-identifier-from-fact` | Scenarios 1–2 |
| EVT-8 | Reactor in a different component from the emitter; a use-case never listens to its own event | constitutional | `manual` | Scenario 3 |
| EVT-9 | A use-case or orchestrator that writes through a repository publishes its event; it leaves after the outermost commit and never on a rollback — except the cascade of a parent's deletion: batch writes only (`updateMany`/`softDeleteMany`/`deleteMany`), injected only by `@Handler`s of `…Deleted` events (directly or through an orchestrator only they inject), one transaction, no event per row; and except a step of a fact every composition running it already announces through another operation of the same aggregate, and bookkeeping nobody can react to, declared one by one with its reason in `turystack.exceptions` | constitutional | `gate:use-case-publishes` | Scenario 1 / ❌ |
| EVT-10 | Nothing delivers a notification inside a request: `notificationService.send` is never awaited, and no domain or app outside the workers, scripts and tests imports `@turystack/nestjs-notifications/testing` (its inline deliverers) | constitutional | `gate:no-inline-email-send` | ❌ |
| EVT-11 | An operation that notifies imports its topic and calls `notificationService.send(topic, …)`; it never imports a template, renders, delivers or reaches the mail provider, Meta, APNs or FCM | constitutional | `gate:email-through-publish` | ❌ |
| EVT-13 | An event announces a real state change: an update that changed nothing writes nothing and publishes nothing — the use-case guards with the entity's `isDirty()` and publishes the `changes` (`before`/`after`) it took from the entity before the write, never changes built from the input; a write whose only data is `updated_at` changes nothing a consumer could act on, so no event announces it — a use-case whose only write is such a dummy publishes nothing (and makes no such write: `REP-11`) | constitutional | `gate:no-dummy-write-lock` · `gate:updated-event-from-entity-changes` · `manual` | Scenario 4 / ❌ |
| EVT-12 | A project that sends notifications deploys their worker: `workers({ app })` in `infra/infra.ts` and an `eventbridge-sqs` handler on `NotificationRequested` in `notifications/` extending `NotificationHandler` | constitutional | `gate:infra-email-pipeline` | ❌ |
| EVT-14 | Every e-mail wears the brand's layout: each app's `NotificationsModule.forRoot` passes `email: { layout: { brand: emailBrand(), stage: config.get('STAGE') } }` (name, signature, and the test banner on every stage but `prd`), and a template (`*.email.tsx`) is only its body, built from the lib's blocks (`EmailHeading`, `EmailText`, `EmailStrong`, `EmailButton`, `EmailCode`) — never raw HTML | constitutional | `gate:email-layout` | ❌ |
| EVT-16 | `actor` and `occurred_at` of a payload are left out of `publish`, which fills them from the operation's context and the app's clock; a use-case writes one only when the fact states it (a webhook's provider and instant); no `*.event-actor.ts` | constitutional | `gate:event-actor-from-publisher` | ❌ |
| EVT-17 | Who a notification goes to is declared once, on the topic (`recipients`: `'team'` with its `permission`, a group, `'listed'`), and a team or a group is resolved in the worker; the use-case names people only when the fact itself fixes them | constitutional | `gate:notification-group-over-list` · `manual` | Scenario 6 / ❌ |
| EVT-15 | A consumer that wants only some events of a type filters in the bus rule — `where` on its `@Handler`, on a business field of the payload (a closed set: `intent`, `kind`), never a nullable one — and holds no `if (…) return` that skips a delivery; the event's schema declares required and non-nullable every field the fact always carries, so no consumer guards a `null` that cannot happen | constitutional | `manual` | Scenario 5 / ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows in this section is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-CON-5` | Event only after the write confirms; recorded with it, delivered at least once. | inside `@Transactional()` on a bus, `publisherService.publish` writes the event to the outbox (`outbox_event`, spread into the schema by `eventOutboxTables(schema)` of `@turystack/nestjs-events/outbox`) in the same transaction, sends it right after the outermost commit and marks it sent; a rollback writes nothing; a row a crash left unsent is resent by the relay the workers stack deploys (every minute, after 60 s); every consumer deduplicates by `<event name>:<identifier>` — at least once, effectively once. Outside a transaction it is sent at once |
| `ARC-IDM-2` | The dedup key comes from the fact. | the key comes from the fact (`order_id` + transition), never generated on arrival |
| `ARC-IDM-3` | The handler is commutative. | the handler decides from `(state, event)`, so a late message cannot corrupt state |
| `ARC-IDM-5` | The event carries absolute state. | the payload carries the resulting state, never a delta |
| `ARC-CON-9` | A read replica is derived; the write declares what it invalidates. | the consumer that maintains a read model invalidates what the write made stale |
| `ARC-CON-13` | An event and a consumer only when another module reacts, an external effect is slow or retried, or one fact fans out. | a consumer in `apps/workers` only for those three; a step of the same domain is an orchestrator, a provider record the answer needs a synchronous idempotent use-case |

`ARC-CON-9` is what the event usually carries on this side: cache, read model,
search index and materialized counter are all derived from the write that has
just confirmed. The question "which reads went stale?" is answered together with
the write — by direct invalidation, TTL or event. What the law forbids is not
having answered it. And the symmetric holds: a business decision reads the
source, never the replica.


---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack · Drizzle · Zod)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into real code**: the standard is zero comments (see Code Quality).

**Registration (once, at the root)** — `PublisherModule` (`@turystack/nestjs-events/publisher`) is global; use-cases only inject `PublisherService`:

A running app always publishes to a bus — an in-memory transport exists only in tests, through `PublisherTestingModule`. The API reads it from its configuration at boot: `PublisherModule.registerAsync({ inject: [ConfigService], useFactory: (configService: ConfigService) => ({ aws: { busName: configService.get('EVENT_BUS_NAME'), ...(emulator && { emulator, region }) }, project }) })`, `emulator` being `AWS_ENDPOINT_URL` on a developer machine (Floci, provisioned by `pnpm infra:local`) and unset on a stage. A missing bus, or an emulator that does not answer for it, fails the boot naming `pnpm docker:up` and `pnpm infra:local`. On a stage the bus is not configured either: the publisher reads `EVENT_BUS_NAME`, which the workers stack injects into the lambdas and `turystack-infra up` writes to SSM `/<stage>/<project>/EVENT_BUS_NAME` for the API (the stage's bus, `<stage>-<project>-bus`). `source` defaults to `project`. Every event goes to that one EventBridge bus, and `name` becomes its `DetailType`. In the workers app, `WorkersModule.register` provides the same `PublisherService`. There is no direct-to-queue publish: a consumer that needs buffering is an `eventbridge-sqs` handler, and the queue is provisioned behind the bus rule.

On a stage the transport is remote. A reaction that runs inside the
publishing process shares its deploy, its scaling and its failure mode, which is
the definition `ARC-TOP-1` uses to say it should have been its own delivery — so
what consumes an event there is always a handler app. A developer machine runs
the same path on the local emulator (Floci): bus, rule, queue, the handler
lambda, SES. Only a unit test has no bus: `PublisherTestingModule` of
`@turystack/nestjs-events/testing`, imported by name, records every event and
hands it, after the commit, to the receivers registered in the same process
(`publisherService.receiveLocally`) — the `NotificationService` registers itself
for `NotificationRequested`, so the test reads the notification from the stores
and outboxes of `@turystack/nestjs-notifications/testing`. Nothing in the
environment selects it.

`publish` returns `void` and is **fire-and-forget**: delivery happens in the background, failure is logged by the lib — **never `await`**, never a try/catch around it. Serialization is superjson (Dates, Maps, Sets preserved). `flush()` belongs to the `Serverless.create` wrapper and to the lib's shutdown — **never** to app code.

**Contract** — every event is declared once with `defineEvent(name, schema)` beside its entity, `domains/<domain>/src/entities/<aggregate>/<aggregate>.event.ts`, its payload the entity's own schema plus `identifier`, and exported from the domain. The domain declares them because the use-cases that publish them are its own and the payload is its schema; a package of contracts above the domain would import the domain that imports it. `packages/events` (`@repo/events`) is the project's catalogue: it re-exports every domain's events for the workers app and lists them (`src/events.constants.ts`) for the blueprint's AsyncAPI document, which `pnpm api:generate` writes from it. The producer and the consumer import the same constant, so the name and the payload cannot drift between them:

```typescript
// domains/iam/src/entities/role/role.event.ts
import { z } from 'zod'

import { defineEvent, eventIdentifierSchema } from '@turystack/nestjs-events'

import { roleSchema } from '@/entities/role/role.schema.js'

const roleEventSchema = roleSchema
  .extend({
    identifier: eventIdentifierSchema,
  })
  .strict()

export const RoleCreated = defineEvent('iam.role_created', roleEventSchema, {
  identifier: (role) => [role.role_id],
})

const roleChangesSchema = z.partialRecord(
  roleSchema.keyof(),
  z.object({ after: z.unknown(), before: z.unknown() }),
)

export const RoleUpdated = defineEvent(
  'iam.role_updated',
  roleEventSchema.extend({ changes: roleChangesSchema }).strict(),
  { identifier: (role) => [role.role_id, role.updated_at] },
)
```

An `*_updated` contract declares `changes`, keyed by the payload's own fields:
a change the entity reports outside the payload fails the publish's parse
instead of reaching the bus.

`publish(event, data)` is the only form. `data` is typed by the schema's input, and takes the whole entity: what the schema does not declare never leaves, at any depth, so nothing is parsed or picked by hand first. What the publisher knows may be left out — a declared `identifier`, `actor`, `occurred_at`. `publish` validates **synchronously** and **throws** on invalid data and on an event the bus would refuse for its size (`EventTooLargeError`, 1 MB), before anything is sent. The parse only validates: the original values are sent, and the consumer's parse applies defaults and transforms exactly once. Delivery stays fire-and-forget.

**Mechanisms per rule (NestJS):**

- **EVT-1** — the `defineEvent` name is the literal `'<domain>.<entity>_<past>'`; the constant is its PascalCase (`RoleCreated`). It becomes the EventBridge `DetailType`.
- **ARC-CON-5, EVT-9** — `this.publisherService.publish(...)` right after the operation's write; never before, never with `await`, never wrapped in `onAfterCommit` by hand — the publisher writes the outbox row on the transaction and sends after the outermost commit itself. The project's only part is the schema's `...eventOutboxTables(schema)` (a PostgreSQL app without it does not boot) and its migration; the relay and the idempotency table are the workers stack's.
- **EVT-7** — the parts sit in the event's `identifier` option, or in `eventIdentifier(...parts)` (`@turystack/nestjs-events`) at the call when they are not in the payload, by the action kind's recipe: `eventIdentifier(roleCreated.role_id)`, `eventIdentifier(roleUpdated.role_id, roleUpdated.updated_at)`, `eventIdentifier(workspaceDeleted.workspace_id, workspaceDeleted.updated_at)`, `eventIdentifier(invoice.invoice_id, 'paid')`, `eventIdentifier(webhook.id)`. The helper joins the parts with `#` (a `%` or `#` inside a part is percent-escaped, so the join is injective), renders a `Date` as its full ISO instant, and throws on an empty, `null`, `undefined`, `NaN` or invalid part — a missing part would collapse two facts into one key. The contract declares it `identifier: eventIdentifierSchema`. A repeatable fact (`role_updated`) never deduplicates against the previous one because its version part moved; a redelivery and a retry of the same fact carry the same key because nothing in it was generated.
- **EVT-9, step of a fact** — the provider's id kept beside an invoice that the same orchestrator then marks paid is one change and one event, `invoice_paid`. `gate:use-case-publishes` accepts the silent write only when every class injecting it is a composition that also runs a publishing operation of the same aggregate (`use-cases/<aggregate>/`); reached by a controller, a handler or a composition that announces another aggregate, it owes its own event — or, when what it writes is bookkeeping (a number sequence, a lock, a provider's id), an entry `{ path, reason }` in `turystack.exceptions` of the root `package.json`, which the gate reports once it keeps nothing.
- **EVT-9, cascade** — `gate:use-case-publishes` skips a writer that publishes nothing only when every repository write in it is `updateMany`/`softDeleteMany`/`deleteMany` and every `@Inject(ItsClass)` outside tests sits in the body of a handler class whose `@Handler` options name only `…Deleted` events (`event: OrganizationDeleted`, `events: [OrganizationDeleted, WorkspaceDeleted]`), or in an orchestrator whose own injectors all do. The gate does not check the transaction nor the filter: the consumer's orchestrator carries `@Transactional()` and each use-case filters by the parent's key and the live state (so a redelivery is a no-op) — a review item.
- **EVT-15** — `@Handler('eventbridge-sqs', { event: InvoicePaid, where: { intent: ['shipping_label'] } })` (`@turystack/nestjs-events/workers`). `where` is typed against the event's payload (`z.input` of its schema): keys are its scalar fields, values of the field's type, so a value the enum lacks does not compile. Operators are the subset EventBridge supports on a rule: a list of values (any of them), `{ 'anything-but': [...] }` (present and none of them; strings only or numbers only), `{ exists: true | false }`; several fields are ANDed. With `{ events: [A, B] }` one `where` applies to all, and only a field every one of them has compiles. The lib writes it into the rule under the envelope's path (`detail.json.data.<field>`) in every stack — `generate`/`deploy`/`dev` (SST `pattern.detail`) and `local` (Floci) — and the architecture document carries it on the trigger (`trigger.where`). A record that reaches the function without matching (a DLQ redrive, a direct invocation) is skipped with a `warn` log carrying `metric: "nestjs_events.where_skipped"`, never handled and never failed — a count above zero is a disagreement between the rule and the runtime, worth an alarm. The rule sees the payload as published and the handler as parsed, so the filter is refused wherever the two can disagree: a field with `.default()`, `.prefault()` or `.catch()`, `{ exists }` or a `null` in the list on an optional field — one more reason the filtered field is required in the event's schema. Also refused at declaration: a `where` on `{ allEvents }` or a source that is no bus, an empty list, a mixed `anything-but`, an unknown operator, a field that is no scalar or that the event's `z.object` does not declare. The patterns were proved on Floci; before a filter carries production traffic, each generated pattern goes through AWS's `TestEventPattern` once, with a matching and a non-matching payload (`@turystack/nestjs-events` › *Filtering on content*). The field it reads is declared in the event's schema as the fact guarantees it — `intent: invoiceIntentSchema`, never `.nullable()` when every publish sets it.
- **EVT-3** — `PublisherService` injected only into use-cases; never into controllers, repositories or entities (see `04-use-cases`).
- **EVT-4** — a side-effect service (notification, audit) never appears in a use-case's `@Inject(...)`.
- **EVT-5** — the reactor's name expresses the action (`releaseStock`, `notifyCarrierAssigned`), not the event.
- **EVT-6** — low volume: pass the entity; high volume: only ids/keys; e-mail: what the template needs.
- **EVT-7** — `publish(RoleCreated, role)` when the event declares its `identifier`; the option, or the `identifier` at the call, reads persisted fields only — `gate:event-identifier-from-fact` refuses `uuidv7`, `randomUUID`, `crypto`, `nanoid`, `Date.now`, `new Date()` and a clock's `.now()` in it, a literal and a hand-made join. The same gate judges the `identifier` of `notificationService.send(topic, { identifier, … })`: `eventIdentifier(otpCreated.otp_id)`, `eventIdentifier(invitation.invitation_id, invitation.updated_at)`, `eventIdentifier(userEmailChanged.user_id, userEmailChanged.updated_at, to)`.
- **EVT-16** — `actor` and `occurred_at` are declared in the event's schema and absent from the call; `gate:event-actor-from-publisher` refuses a `*.event-actor.ts` and an `actor:` whose value is a call.
- **EVT-17** — `gate:notification-group-over-list` warns of a `recipient_user_ids` mapped from a list in a publishing file; `assertTopicPermissions(topics, catalogue)` and `assertTopicCategories` prove, in the project's test, that every team topic names a real permission and every topic a real category.
- **EVT-8** — reactor in a separate component, never alongside the use-case that published it.
- **EVT-13** — `const roleDirty = role.isDirty()` then `if (!roleDirty) { return role }` before the write; `const roleChanges = role.changes()` before `roleRepository.update(role)` (the refreshed entity reports none); `changes` in the payload beside the spread entity. Publishing or not is the use-case's decision, made through the entity: `publish` never inspects `changes` and sends what it is given. `gate:updated-event-from-entity-changes` enforces the rule on every update `publish` whose payload carries `changes` — `changes` taken from the entity's `changes()`, and the publish guarded by that entity's `isDirty()` in its own function.

### ✅ How to do it

**Scenario 1 — simple case: publish the full entity:** `[EVT-1, ARC-CON-5, EVT-6, EVT-7, EVT-9]`
```typescript
@Transactional()
async execute(input: CreateRoleInput) {
  const roleCreated = await this.roleRepository.insert(input)

  this.publisherService.publish(RoleCreated, roleCreated)

  return roleCreated
}
```

The use-case is in the role's context and injects `Repository<'role'>`;
the event names its idempotency key — for a create, the id of the row —, only
the schema's columns leave (`is_test` never rides the bus), and the publish is
never awaited — it is recorded with the write and leaves after the commit
(`UC-11`).

**Scenario 2 — high volume: normalized payload (ids only):** `[EVT-1, ARC-CON-5, EVT-6, EVT-7]`
Many events per second, so the whole entity does not ship:

```typescript
this.publisherService.publish(ShipmentTracked, {
  shipment_id: shipment.shipment_id,
  warehouse_id: shipment.warehouse_id,
})
```

**Scenario 3 — reactor in ANOTHER app, named after the intent:** `[EVT-4, EVT-5, EVT-8]`
```typescript
@Handler('eventbridge-sqs', { event: OrderCancelled }, { queue: { /* … */ } })
export class ReleaseStockHandler {
  constructor(private readonly releaseStockUseCase: ReleaseStockUseCase) {}

  async execute(order: OrderCancelled) {
    return this.releaseStockUseCase.execute(order)
  }
}
```
> The handler lives in its own app under `apps/`, and the name says the intent —
> `ReleaseStockHandler`, never `OnOrderCancelledHandler` (see
> `08-background-handlers`). The notification worker is the one handler the
> project is born with, and its body is the library's: `apps/workers` declares
> `@Handler('eventbridge-sqs', { event: NotificationRequested }) class
> SendNotificationHandler extends NotificationHandler {}` in `notifications/`
> (`EVT-4`, `EVT-12`).

**Scenario 4 — an update publishes its changes, or nothing:** `[EVT-13, EVT-7, EVT-9, ENT-10, REP-12]`
```typescript
// inside the `@Transactional()` method that loaded the role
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
```

The edit only assigns (`ENT-10`); a request that renames the role to the name
it already has stops at `isDirty()` — nothing written, `updated_at` unmoved,
nothing published. `roleChanges` is taken before `update`, which hands back the
same instance with a fresh snapshot, and the event's `identifier` is the row id
plus the `updated_at` that write stamped (`EVT-7`), so each real edit is its own
fact.

**Scenario 5 — a consumer that wants only some of the events, filtered by the bus:** `[EVT-15, EVT-5, BGH-2]`

```typescript
// domains/billing/src/entities/invoice/invoice.event.ts
export const InvoicePaid = defineEvent(
  'billing.invoice_paid',
  invoiceEventDataSchema
    .extend({
      identifier: eventIdentifierSchema,
      intent: invoiceIntentSchema,
    })
    .strict(),
)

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

`intent` is a closed set every paid invoice carries — `order`,
`shipping_label`, `platform_plan` — so it is required in the schema and the rule
can match on it: an order's payment never wakes this function. The same
holds for an id the fact always carries: `store.store_member_linked` is
published only once the member has a person, so its schema declares `user_id`
required and non-nullable, and none of its consumers checks it. The E2E proves
both sides: an event that does not match the filter invokes nothing, one that
matches produces the effect (`12-testing.md` › `TST-8`).

**Scenario 6 — the use-case notifies, right after its write:** `[EVT-4, EVT-7, EVT-11, EVT-10]`

```typescript
// domains/iam/src/notifications/invitation-created.topic.ts
import { invitationEmail } from './emails/invitation.email.js'           // the domain's own template, beside the topic

export const invitationCreatedTopic = defineTopic({
  id: 'iam.invitation_created',
  category: 'iam',
  mandatory: true,
  recipients: 'listed',
  payload: z.object({ invitation_url: z.string().url(), organization_name: z.string() }),
  channels: { email: { template: invitationEmail } },
})

// domains/iam/src/use-cases/invitation/create-invitation/create-invitation.use-case.ts
@Transactional()
async execute(input: CreateInvitationInput) {
  const invitationCreated = await this.invitationRepository.insert(invitation)

  this.publisherService.publish(InvitationCreated, invitationCreated)
  this.notificationService.send(invitationCreatedTopic, {
    identifier: eventIdentifier(invitationCreated.invitation_id, invitationCreated.updated_at),
    payload: { invitation_url: invitationUrl, organization_name: organization.name },
    recipient_contacts: [{ email: invitationCreated.email, locale: input.locale }],
  })

  return invitationCreated
}
```

> `send` validates the payload against the topic on the spot and returns
> nothing — never `await`. Inside the transaction its `NotificationRequested`
> rides the outbox and leaves after the commit, so a rollback notifies nobody;
> the worker records the inbox row (for a person with an account) and delivers
> each channel once per `<channel>:<topic>:<recipient>:<identifier>`. The
> invited person has no account, so the fact fixes the address: `'listed'`.

A notice to people the domain knows is a group, and the use-case names none:

```typescript
// domains/shipping/src/notifications/warehouse-customers.recipients.ts
export const warehouseCustomers = defineNotificationRecipients({
  id: 'shipping.waiting_customers',
  input: z.object({ warehouse_id: idSchema('whs') }),
  resolve: WarehouseCustomersRecipients, // a provider of the domain: resolve({ warehouse_id }) answers user ids
})

// domains/shipping/src/notifications/warehouse-closed.topic.ts
export const warehouseClosedTopic = defineTopic({ …, recipients: warehouseCustomers, notifyActor: false })

// the use-case
this.notificationService.send(warehouseClosedTopic, {
  identifier: eventIdentifier(warehouse.warehouse_id, warehouse.updated_at),
  payload: { warehouse_name: warehouse.name },
  recipients_input: { warehouse_id: warehouse.warehouse_id },
  organization_id: warehouse.organization_id,
})
```

**Scenario 7 — an alert is calculated, never stored:** `[PRJ-15]`

```typescript
// domains/billing/src/notifications/alerts/invoice-past-due.alert.ts — the kind, no query
export const invoicePastDueAlert = defineNotificationAlert({
  id: 'billing.invoice_past_due',
  category: 'billing',
  audience: 'console',
  level: 'critical',                                   // 'critical' | 'warning' | 'info'
  permission: 'console:invoice.read',                  // checked per person, after the query
  variables: z.object({ invoice_number: z.string(), amount: z.number() }),
  action: { kind: 'open', to: (alert) => `/billing/invoices/${alert.subject_id}` },
})

// domains/billing/src/notifications/billing.alerts.ts — the domain's ONE statement
const invoice = tables.invoice                         // of @acme/database, so a rename fails the build (REP-L6)
const paymentMethod = tables.payment_method

export const billingAlertSource = defineNotificationAlertSource({
  alerts: [invoicePastDueAlert, paymentMethodExpiringAlert],
  query: (scope) => sql`
    select 'billing.invoice_past_due' as alert_id, ${invoice.invoice_id} as subject_id, ${invoice.due_at} as since,
           jsonb_build_object('invoice_number', ${invoice.number}, 'amount', ${invoice.amount_due}) as variables
      from ${invoice}
     where ${invoice.organization_id} = ${scope.organization_id} and ${invoice.status} = 'open' and ${invoice.due_at} < now()
    union all
    select 'billing.payment_method_expiring', ${paymentMethod.payment_method_id}, null,
           jsonb_build_object('last4', ${paymentMethod.last4})
      from ${paymentMethod}
     where ${paymentMethod.organization_id} = ${scope.organization_id} and ${paymentMethod.expires_at} < now() + interval '30 days'
  `,
})

// apps/api/src/modules/platform/notifications.module.ts
NotificationsModule.forRoot((config) => ({ topics: [...iamTopics, ...billingTopics], alertSources: [billingAlertSource], … }))
```

> An alert is what is open to do right now: paying the invoice makes the
> source's statement stop returning it — nothing to close, no event, no row,
> no cache. A fact that happened once (the invoice was paid) is a topic sent
> with `notificationService.send`; a condition that holds while it lasts is
> an alert.
>
> Each domain has **one source**: one SQL statement (drizzle `sql`, tables and
> columns typed from the schema, the scope's values bound, never concatenated)
> whose rows are exactly
> `alert_id`, `subject_id`, `since`, `variables` — its alert kinds
> `union all`ed, joins with other domains' tables allowed. The lib runs every
> source with one `Promise.all` on PostgreSQL when `GET /notification-alerts`
> is read; a failing statement or a row that does not match its alert fails
> the whole list. **Every source has a test on a real database**
> (`billing.alerts.test.ts`, its rows for a seeded scope).

### ❌ Never do

```typescript
// ❌ [EVT-1] a weak entity's event under its short name — the reader cannot tell whose sequence or preference it is
export const LabelPrefixUpdated = defineEvent('shipping.label_prefix_updated', shippingLabelSequenceEventSchema)
export const PreferenceUpdated = defineEvent('notification.preference_updated', notificationPreferenceEventSchema)
// ✅ 'shipping.shipping_label_sequence_prefix_changed' (ShippingLabelSequencePrefixChanged),
//    'notification.notification_preference_updated' (NotificationPreferenceUpdated)

// ❌ [EVT-4] a topic answering a domain event, or a consumer that notifies for the use-case — the use-case that holds the fact sends its topic
@Handler('eventbridge-sqs', { event: InvitationCreated }) class SendInvitationEmailHandler { /* notificationService.send(…) */ }

// ❌ [EVT-6] in the simple case, sending a thin payload and making the reactor fetch it again
this.publisherService.publish(OrderCancelled, { order_id: order.order_id })
class ReleaseStockHandler {
  async execute(payload) { const order = await this.getOrderUseCase.execute(payload.order_id) }
}

// ❌ [EVT-10, EVT-11] awaiting the send, importing a template into the use-case, or a sender port in front of nestjs-notifications
await this.notificationService.send(codeRequestedTopic, input) // ✅ this.notificationService.send(codeRequestedTopic, input) — no await
import { codeEmail } from '@/notifications/emails/code.email.js' // ✅ import { codeRequestedTopic } from '@/notifications/code-requested.topic.js'
constructor(@Inject(IAM_SENDER) private readonly iamSender: IamSender) {}

// ❌ [EVT-9] scheduling the publish by hand — the publisher already waits for the outermost commit
onAfterCommit(() => this.publisherService.publish(RoleCreated, payload))

// ❌ [EVT-9] a parent's deletion fanned out as one event per child row — the parent's `…_deleted` is the fact
for (const member of live) { member.end(now); await this.storeMemberRepository.update(member); this.publisherService.publish(StoreMemberEnded, …) }
// ✅ await this.storeMemberRepository.updateMany({ data: { ended_at: now, status: 'ended' }, where: (fields, { and, eq, ne }) => and(eq(fields.organization_id, input.organization_id), ne(fields.status, 'ended')) })

// ❌ (contract — see Contract above) a string name or an inline payload type; the event is declared beside its entity
this.publisherService.publish({ name: 'invite.created', data })

// ❌ [EVT-3] an action that changes state and publishes nothing, or a status change published as a generic update
await this.invoiceRepository.updateById(invoice.invoice_id, { status: invoice.status })
this.publisherService.publish(InvoiceUpdated, invoice) // use InvoiceVoided

// ❌ [EVT-7] an identifier generated at publish time — a retry of the same fact becomes a second fact
this.publisherService.publish(RoleUpdated, { ...payload, identifier: uuidv7() })
this.publisherService.publish(RoleUpdated, { ...payload, identifier: `${role.role_id}:${Date.now()}` })
// ✅ identifier: eventIdentifier(roleUpdated.role_id, roleUpdated.updated_at) — the version the write persisted

// ❌ [EVT-16] building what the publisher fills
this.publisherService.publish(RoleCreated, { ...role, actor: eventActorOf(this.contextService.get()), occurred_at: this.clockService.now() })

// ❌ [EVT-17] reading everyone inside the operation to name them — a group on the topic, or 'team' with its permission
const members = await this.membershipRepository.findMany({ where })
this.notificationService.send(productCreatedTopic, { …, recipient_user_ids: members.map((member) => member.user_id) })

// ❌ [EVT-7] a notification keyed by the clock or by a literal
this.notificationService.send(codeRequestedTopic, { identifier: eventIdentifier(input.target, new Date()), payload, recipient_contacts: recipientContacts }) // ✅ eventIdentifier(otpCreated.otp_id)
this.notificationService.send(emailChangedTopic, { identifier: 'email-changed', payload, recipient_contacts: recipientContacts }) // every change after the first is dropped — ✅ eventIdentifier(userEmailChanged.user_id, userEmailChanged.updated_at)

// ❌ [EVT-7] a repeatable fact keyed on the id alone, or on a column nothing advances
this.publisherService.publish(OtpCreated, { ...otp, identifier: eventIdentifier(user.user_id) }) // ✅ otp.otp_id
this.publisherService.publish(RoleUpdated, { ...role, identifier: eventIdentifier(role.role_id) }) // every update after the first is dropped

// ❌ [EVT-13] an update published with no isDirty() guard — the same name sent twice is two events and a bumped version
role.rename(input.name)
const roleUpdated = await this.roleRepository.update(role)
this.publisherService.publish(RoleUpdated, { ...payload, changes: roleUpdated.changes(), identifier }) // empty, sent anyway: no isDirty() guard

// ❌ [EVT-13] changes built from the input — every field the form resent is announced as changed
this.publisherService.publish(RoleUpdated, { ...payload, changes: { name: { before: role.name, after: input.name } }, identifier })

// ❌ [EVT-13, REP-11] a write that only touches updated_at, to hold the row, announced as a fact
await this.organizationRepository.updateMany({ data: { updated_at: now }, where })
this.publisherService.publish(OrganizationLocked, payload) // read the rows with lock: 'update'; publish nothing

// ❌ [EVT-15] a consumer that skips in code what the rule could have dropped — every invoice wakes the function
@Handler('eventbridge-sqs', { event: InvoicePaid })
class SettleShippingLabelHandler {
  async execute(invoice: EventPayload<typeof InvoicePaid>) {
    if (invoice.intent !== 'shipping_label') return
  }
}
// ✅ @Handler('eventbridge-sqs', { event: InvoicePaid, where: { intent: ['shipping_label'] } })

// ❌ [EVT-15] a nullable field the fact always carries — every consumer guards a null that never comes
export const StoreMemberLinked = defineEvent('store.store_member_linked', storeMemberEventSchema.extend({ user_id: userSchema.shape.user_id.nullable() }))
if (event.user_id === null) return                                  // ✅ user_id required in the schema; no guard

// ❌ [EVT-15] a filter on a field that may be null
@Handler('eventbridge-sqs', { event: InvoicePaid, where: { shipping_label_id: { exists: true } } }) // null counts as present: every invoice passes — ✅ where: { intent: ['shipping_label'] }

// ❌ [ARC-CON-13] a step of the same domain, or a record the answer needs, moved to a consumer
@Handler('eventbridge-sqs', { event: OrganizationCreated })
class CreateDefaultWorkspaceHandler {}                             // ✅ a step of the create-organization orchestrator
@Handler('eventbridge-sqs', { event: BuyerCreated })
class CreateStripeCustomerHandler {}                               // ✅ created on first need, synchronously and idempotently, in the use-case that needs it

// ❌ [EVT-5] named after the event, not after the intent
class OnOrderCancelledHandler {}

// ❌ [ARC-CON-5] publishing before success
this.publisherService.publish(InviteCreated, data)
await this.inviteRepository.insert(input)

// ❌ (fire-and-forget — see 00-overview) awaiting the publish; it returns void and the lib logs the failure
await this.publisherService.publish(InviteCreated, data)
```

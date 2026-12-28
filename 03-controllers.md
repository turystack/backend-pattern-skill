# Controllers

**Concept.** Transport boundary: it translates HTTP ↔ application call. Thin — it validates the input, delegates to the use-case, returns the response. No business rule, no data access, no transaction.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack · Zod. The split, `XXX-n` versus `XXX-Ln`, and why an `ARC-…` law
> is cited and never restated: `turystack-backend-pattern` › *How a section is
> written*.

---

**Rules defined here:** `CTL-2` · `CTL-4` · `CTL-5` · `CTL-6` · `CTL-7` ·
`CTL-8` · `CTL-9` · `CTL-10` · `CTL-11` · `CTL-12` · `CTL-13` · `CTL-14` · `CTL-15` · `CTL-16` · `CTL-17` · `CTL-18` · `CTL-19` · `CTL-L1` · `CTL-L2` · `CTL-L3` — the law is the *Invariants* table below; every
❌ item cites the id it violates.

**Retired ids:** `CTL-1` · `CTL-3` — retired, not renumbered. A review or
commit citing one points at a rule that no longer exists; the number is never
reused.

## 🌐 Generic pattern (portable — stack-independent)

**ARC-DEL-1 — thin controller.**

The controller validates the input shape at the edge, delegates execution to the use-case (typically 1 route → 1 use-case) and returns the response. It never contains a business rule, never accesses a repository or adapter directly, never runs a transaction. **[ARC-DEL-1]**

**CTL-2 — multiple surfaces.**

A codebase may expose several **HTTP surfaces**, one per consumer (e.g. a client app, the operations console, a store app, the backoffice), each with its own route prefix and its own OpenAPI document. Webhooks from external providers live in an isolated surface, separate from the consumption APIs. The logic lives in the shared domain layer; the controller is only the per-surface edge.

The route's **tag is an entity of the domain that owns the route**, in PascalCase — the domain being the controller's folder (`controllers/<audience>/<domain>/…`; a provider's webhook under `webhooks/billing/` belongs to `billing` and is tagged `BillingWebhook`, never `Stripe`). The tag groups the reference and names the generated SDK's module, so a tag that is a screen (`Board`), a provider or a read model no table holds opens a heading nothing answers for and splits one entity across headings. A screen that aggregates several sources is a **derived read of its main entity**: a sub-resource named by a plural noun of the product under that entity's collection (`shipments/pickup-cards`, never a screen's name such as `board-cards`), carrying that entity's tag. The exceptions are named by the owner, one by one, and nothing else passes:

| Tag | Path and folder | Why it is no entity's tag |
|---|---|---|
| `Profile` | only on a path that starts with `profile` — `profile`, `profile/impact`, `profile:delete-account`; folder `profile/` | the session's singleton |
| `Otp` | `otp` · `otps`; folder `otp/` | a code sent, the API's own resource |
| `PlatformPlan` | `platform-plans`; folder `platform-plan/` | the platform's plan, a resource of the API |
| `PaymentMethod` | `payment-methods`; folder `payment-method/` | a card the provider keeps; no table of ours holds it |
| `Storage` | `storage:sign-upload` · `storage:sign-download`; folder `storage/` | a signed upload or download, no row behind it |
| `Term` | `terms`, `terms/{kind}`, `terms/{kind}/impact`, `terms/{kind}:publish-version`, `terms/pending-terms`; folder `term/` | the term of a kind, derived from its versions by (`organization_id`, `kind`) with no table of its own, only in a domain that has `TermVersion` — the versions and the acceptances keep their tables (`term_version`, `term_acceptance`) |

The list is `NAMED_RESOURCES` of `gate:route-tag-entity`: an exception is a decision written there, never a pattern a new tag can slip through. Two surfaces keep a path no collection names, and only their path is exempt — the tag is still an entity: the `auth` audience keeps the public paths of the flow that runs before a session exists (`sign-in`, `sign-up`, `password-reset`, `code`), tagged by the entity the step acts on (`Session`, `User`); and the `webhooks` audience keeps the URL configured at the provider, one segment naming it (`stripe`, `app-store`), tagged `BillingWebhook`, with the provider in the operationId too (`receiveStripeEvent`). **[CTL-2]**

**ARC-SEC-1 — scope from the auth context, never from client input.**

On every surface with an authenticated user, the scope identifier (`organization_id`, `user_id`) is extracted from the authenticated context and injected by the controller — **never** trusted from the client's body/query/params:

- **Client surface** → scope **forced** from the authenticated context (the identity itself), never from input.
- **Operator surface** → the **operator organization's** scope, forced by the permission; limited to their org.
- **Internal surface** → on a table with readers, the same operation with the operator's reader (`REP-13`, `UC-14`); on a table without readers, **no** forced scope, and so **its own operation**: a read across organizations is a separate use-case whose name says so (`ListOrdersAcrossOrganizationsUseCase`, `turystack-modeling-pattern` › `SCP-6`), never the client's use-case with the scope left out. The organization identifier comes in as an **optional filter** in the standard query, since the internal user queries **across** organizations.

The use-case receives the id and asserts/filters internally. **[ARC-SEC-1]**

**CTL-4 — permission gating (mandatory on every protected route).**

Every route that requires authenticated access must combine two levels of protection:

1. **Surface access** — checks whether the profile has permission to access the API (e.g. `access:bko`, `access:ops`). Applies to **all** endpoints of the surface.
2. **Resource permission** — checks whether the profile has permission for the specific resource (e.g. `invite:read`) **and** restricts the scope (see ARC-SEC-1). Applies per route.

Fully protected controllers stack both; controllers with a public/protected mix omit the surface level from the class and apply it per route. **[CTL-4]**

**CTL-14 — every action has its own permission.**

An action route — each custom method, each `DELETE` — is gated by the permission named for its verb: `order:cancel`, `invoice:void`, `member:remove`, whose stored key is `<audience>:<resource>.<action>` (`turystack-modeling-pattern` › `IAM-5`). It never borrows `<resource>:update` or another verb's key, in the same controller or in another one: one key names one action, and an action that only calculates (a preview, a quote, a simulation) has its own too. The same action offered to two audiences — the same method and path in `console` and `management` — is one action, and follows the permission catalogue: a role that may edit a record is not, by that, a role that may void it, and the person who decides the roles must be able to grant one without the other. The person's own profile and sessions — `<audience>:profile.*`, held by every role and never granted apart — are self-service and not read. **[CTL-14]**

**The impact read asks for the key of the action it previews.** `GET <target>/impact?action=<verb>` (`CTL-9`) shows what an action would do before anyone runs it, so it is gated by that action's key, never by the resource's read: a person who may not delete a product does not learn what deleting it would break. One impact route serves every action of its target, so its permission is a map, not a key — the verb in the query picks the key:

| `action` | Key checked | Because the action route is |
|---|---|---|
| `delete` | `console:product.delete` | `DELETE products/{product_id}` |
| `update` | `console:product.update` | `PATCH`/`PUT products/{product_id}` |
| `archive` (any other verb) | `console:product.archive` | `POST products/{product_id}:archive` |

The key of each verb is exactly the key of that verb's action route on the same target — the resource's `update` is legitimate there, being the `PATCH`'s own key. Holding the read, or another verb's key, is a `403`; a value outside the map — or none, or two — is a `400` with the same body the query's enum answers, because there is no permission to judge for a verb that names none. **[CTL-14]**

**CTL-15 — every route is named by its intention: `operationId` = verb + resource.**

A route declares its `operationId` in camelCase: the verb of the use-case or orchestrator it calls, from the verb table (`04-use-cases.md` › `UC-13`), then the resource — `listRoles`, `getRole`, `createRole`, `updateRole`, `deleteRole`, `changeMemberRole`, `revokeInvitation`, `inviteMember`, `signIn`. The name is what every consumer is generated from: the SDK hook is `use` + the operationId (`useRevokeInvitation`), the client function the operationId itself, so a name derived from the path (`post_console_invitations_invitation_id_revoke` → `usePostConsoleInvitationsInvitationIdRevoke`) or a bare verb (`revoke` → `useRevoke`) says where the route lives and not what it does. An impact read is `get<Resource>Impact`, a counts read `get<Resource>Counts`, an availability read `get<Resource>Availability`. The verb is the operation's, never the HTTP method's: `DELETE members/{membership_id}` calls `RemoveMemberOrchestrator`, so it is `removeMember`, not `deleteMember`. The resource is the entity's whole name, and a weak entity's carries its context (`turystack-modeling-pattern` › `TAB-19`): `listShippingLabelSequences`, `getShippingLabelSequence`, `changeShippingLabelSequencePrefix`, `listProductPrices` — never `getLabelSequence` or `listPrices`. The contract's export is spelled from the same name, `shippingLabelSequenceConsoleRoutes`, never `labelSequenceConsoleRoutes`. **[CTL-15]**

**CTL-5 — endpoint ordering by HTTP method.**

Inside the controller, endpoints are always listed in this order: GET → POST → PUT → PATCH → DELETE. **[CTL-5]**

**CTL-6 — terse route documentation.**

Each route's `summary`/`description` are terse: action + noun, with no scope qualifiers ("of the organization", "for operators", "in the global catalogue"). The summary is verb + entity in Title Case, at most six words (`List Invoices`, `Get Invoice Impact`); the description is one sentence of at most 100 characters (`Pays an open invoice.`); a field's description at most 60 (`SCH-4`). None names an error code — the response of its status lists it — and a rule, a refusal or an effect is the docs', never the reference's. **[CTL-6]**

**CTL-7 — business action = custom method with `:verb` (ALWAYS, MANDATORY).**

A route that performs an **action** on a resource (not plain CRUD) uses the custom method pattern: the verb goes into the path **separated by `:`**, attached to the resource — `POST /invoices/:invoice_id:pay`, `POST /orders/:order_id:cancel`, `POST /users/:user_id:activate`. Never the verb as a segment (`/invoices/:invoice_id/pay`): a path segment is a **resource/relationship** (`/workspaces/:workspace_id/invites`), never an action. The custom method's HTTP method is always `POST`. The verb has one grammar: one camelCase word (`cancel`, `markPaid`) or kebab-case words (`mark-paid`), letters only — no `_`, no digit, no run of capitals (`exportCSV`). On the wire (`?action=`, `can.<verb>`) it is snake_case: `markPaid` and `mark-paid` are both `mark_paid`, so the two on one target are refused. A path param is `{snake_case}` in the contract (`{order_id}`), and a `:` appears only in the last segment. **[CTL-7]**

**A segment names a collection, in kebab-case, plural.** A resource segment is lowercase words joined by `-`, its last word plural: `orders`, `order-items`, `product-prices`, `store-members`, `term-versions`. Never camelCase nor snake_case — the URL spells the collection one way, and `orderItems` beside `order-items` is two spellings of one resource. A hyphen joins the words of a noun; it never hides an action: a segment whose last word is singular (`cancellation-impact`, `label-sequence`) or whose first word is a verb of the table or the lifecycle (`create-orders`, `revoke-invitations`) is refused. A singular segment is a resource only when it is a singleton the skill names (`availability`, `impact`, `profile`, below). The target of a custom method is spelled the same way, and may be a singleton (`session:sign-out`, `profile:delete-account`). **[CTL-7]**

```text
✅ GET    order-items                                  a collection, kebab-case plural
✅ POST   order-items/{order_item_id}:return           the action stays a custom method
✅ GET    stores/{store_id}/term-versions              a nested collection
✅ GET    store-members/{store_member_id}/impact       CTL-9's read on a kebab-case collection
❌ GET    orderItems · order_items                     camelCase / snake_case
❌ GET    orders/{order_id}/cancellation-impact        a nominalized action: the last word is singular
❌ POST   create-orders                                a verb of the table wearing a plural
❌ POST   order-items/{order_item_id}/return           a verb as a segment — use order-items/{order_item_id}:return
❌ GET    label-sequence                               singular, and no singleton the skill names
```

**A weak entity's collection carries its context.** When the resource is an
entity, the segment is the entity's name in kebab-case plural. A weak entity
(`turystack-modeling-pattern` › `TAB-19`) keeps its context there, as it does
in its folder and its class: `shipping-label-sequences`, `product-prices`,
`notification-preferences`, `store-locations`, `customer-addresses`. Never the
short name the context was cut from (`label-sequences`, `prices`,
`preferences`, `locations`, `addresses`), and that holds when the collection is
nested under its owner too: `stores/{store_id}/store-locations`, not
`stores/{store_id}/locations`. It is a collection with the id in the path, even
when there is one row per organization, because its list answers that one row;
it is a singleton only if it is one of the singletons named above. The owner's
named resources of `CTL-2` are the exceptions, and only they: `terms` is the
term of a kind where the domain has `TermVersion` (derived from the versions,
addressed by `{kind}`), and `otp`, `platform-plans`, `payment-methods` and
`storage` are resources of the API by name. The id in the path is the row's key
as `turystack-modeling-pattern` › `TAB-2` names it — for a weak entity its
whole name + `_id` (`{shipping_label_sequence_id}`, `{product_price_id}`, never
`{label_sequence_id}` or `{price_id}`) — because the Design's state finds the
row by the parameter's name (`turystack-architecture-pattern` › `ARC-CTR-15`).
`gate:contract-entity-name` reads each route contract against its domain's
`entities/` folders, and refuses a segment that is a weak entity's short name
or its plural; with the domain's `database.tables.ts`, it also refuses an id
after a weak entity's collection that is not its whole name + `_id`.
**[CTL-7]**

```text
✅ GET    shipping-label-sequences                               the weak entity, its whole name, a collection
✅ GET    shipping-label-sequences/{shipping_label_sequence_id}  …its item, the row's key in the path
✅ PATCH  shipping-label-sequences/{shipping_label_sequence_id}
✅ GET    stores/{store_id}/store-locations                      nested under its owner, still its whole name
❌ GET    label-sequence                                         a singleton no rule names, and no context
❌ GET    label-sequences/{label_sequence_id}                    plural, but the context is gone
❌ GET    shipping-label-sequences/{label_sequence_id}           the whole name in the segment, the short one in the key
❌ GET    prices · preferences · locations                       the short name of product-prices, notification-preferences…
✅ GET    terms/{kind}                                           the owner's named exception: Term, beside TermVersion (CTL-2)
```

**The auth surface is the one exception.** Sign-in, sign-up, the sign-in code, sign-in with a code and the social sign-in (`POST auth/sign-in`, `auth/sign-up`, `auth/code`, `auth/sign-in-with-code`, `auth/social`) are steps of an OAuth authorization in progress, posted by a person who has no session yet. Each one either completes the pending authorization the controller holds or prepares it; none acts on a resource, so there is no resource for a `::verb` to attach to, and a segment there names the step. The exception is identified by what the route *is*, never by its name: a route is on the auth surface when **all three** hold — its controller injects the `OAuthService` of `@turystack/nestjs-oauth` (the controller holding the authorization), the route is `@Public()` (the `Public` of `@turystack/nestjs-access`), and its method is `POST`. An authenticated route on that controller, a `GET` on it, and a public route on any other controller are all held to the rule. **[CTL-7]**

**A provider's webhook endpoint is the second.** Webhooks live in their own surface (`CTL-2`), and the route a provider posts its events to acts on no resource of the product: it receives them. Its one segment names the provider, kebab-case — `POST stripe`, `POST app-store`, `POST google-play` on the `webhooks` audience of the contract. Only that shape is exempt: a `GET` there, a second segment (`stripe/events`), or the same path on any other audience is held to the rule. **[CTL-7]**

```text
✅ POST   stripe          (audience webhooks)     the provider's endpoint
✅ POST   app-store       (audience webhooks)
❌ POST   stripe          (audience console)      a singular segment off the webhooks surface
❌ POST   stripe/events   (audience webhooks)     more than the provider: a segment is a collection again
```

**CTL-8 — a uniqueness rule exposes its own availability read.**

A consumer that needs to know whether a value is still free gets a **dedicated
endpoint**. A filtered listing answered with one row is not an availability
check: it is a **second implementation of the constraint**, written by whoever
consumes it, and it diverges the first time the rule gains a condition —
case-insensitive, scoped per organization, ignoring archived rows. The authority
owns the rule; the consumer receives the verdict. If the endpoint does not exist
yet, that is a contract blocker (`ARC-CTR-5`), never a license to reconstruct
the rule in the consumer.

The shape is standard so it is never negotiated per feature:

```text
path         GET /{resources}/availability
query        field · value · exclude_{entity}_id?
status       200 — always
body         { available, field, value, reason? }
reason       { code, message } — the SAME catalogue code the write throws
permission   the permission of the write it guards, not the resource's read
```

Five properties carry the whole design:

**`availability` is a noun, so it is a sub-resource** of the collection and
`CTL-7` stays intact. It is not a custom method: `::` is POST-only by
construction, and nothing here is written.

**`field` is an enum of the entity's unique fields**, so the generated contract
publishes the list of what is actually unique — a consumer probing a field that
carries no constraint fails to compile instead of asking a question the backend
cannot answer.

**Taken is not an HTTP error.** The answer is `200` with `available: false`. A
`409` would land the consumer in its error branch, where a taken value and a
dead network look identical — and the consumer would have to guess which of the
two should block the submit.

**The reason carries the same catalogue code the write throws.** The read that
warns and the write that refuses speak with one voice (`ARC-ERR-1`,
`ARC-ERR-2`), so the sentence the user reads before submitting and the one they
read after a lost race are the same sentence, and neither can drift from the
other.

**The read is advisory.** It reserves nothing and locks nothing: between the
answer and the write, another request may take the value. The constraint at the
authority is what decides (`ARC-CON-4`) — same non-binding property a blast
radius preview has (`ARC-CON-11`). `exclude_{entity}_id` exists because an edit
must not collide with its own record.

One narrow adjustment, with its reason: when the read is **public** (a sign-up
screen checking a free username), it is an enumeration oracle and needs an abuse
limit like any other public surface — one the project adds, since the generated
project ships no rate-limit store (see `11-security.md` › *Limits*). **[CTL-8]**

**CTL-9 — an action states what it reaches, and reads it from the authority.**

Every **action route** — every custom method (`POST /orders/{order_id}:cancel`,
`POST /orders:bulk-cancel`, `POST /session:sign-out`) and every `DELETE`
(`DELETE /orders/{order_id}`, `DELETE /orders`) — states one decision in the
contract: `impact: 'read'` or `impact: 'none'`. On an item it also states `can`
(`ENT-9`); on a collection or a singleton it does not, since no single
record's read could carry the verdict. A `PATCH`/`PUT` that is really a state
transition (`PATCH /orders/{order_id} { status: 'cancelled' }`) cannot be told
from an edit by its shape — that part stays `manual`, and the fix is the
custom method `CTL-7` asks for. `'none'` says the action reaches nothing
but its target and can be confirmed on its name. `'read'` says it reaches other
records or cannot be undone, and then the confirmation reads the radius from the
authority before the decision (`ARC-CON-11`) through one standard route:

```text
path         GET /{resources}/{id}/impact?action=<verb>
             GET /{resources}/impact?action=<verb> — a collection's action
query        action · a required enum of the target's verbs; `delete` for the
             DELETE; a multi-word verb as the wire spells a value
             (`mark-paid` → mark_paid)
status       200 — always, blocked included
body         { action, reversible, notice, impacted, blocking }
             impacted  [{ kind, count, sample: [{ id, label }] ≤ 20 }]
             blocking  [{ code, count }] — catalogue codes, like any error
permission   the permission of the action it previews, not the resource's read
```

**`impact` is a noun, so it is a singleton sub-resource** of the item, like
`availability` (`CTL-8`): the action itself stays a `::verb`, and reading
what it would do is not doing it. An action on the signed-in person's
`profile` singleton (`POST profile:delete-account`) reads its radius the same
way, `GET profile/impact?action=delete_account` — the one place a singleton
segment stands before another: ✅ `GET profile/impact` · ❌ `POST profile/impact`
· ❌ `GET profile/photos`. One route serves every action of the item,
keyed by `?action=`; a `cancel-impact` segment is the nominalized verb `CTL-7`
refuses.

**The decision is never absent.** An action no one asked about and an action
someone decided reaches nothing would look the same; the contract refuses the
first so only the second exists.

**The read is advisory**, like every preview (`ARC-CON-11`): the write counts
again inside its own boundary and refuses with a rule error when the radius
grew. `blocking` is not a substitute for that refusal; it is the same refusal,
said before the click.

The impact read's mocks are named for the four confirmations a person
validates: `default` (a radius with impacted records), `notice` (no radius, one
alert line), `blocked` (a non-empty `blocking`) and `irreversible`
(`reversible: false`, the acknowledged confirmation — a checkbox the person
ticks before the confirm is offered, as `ActionImpact` renders it). A
confirmation the action can never reach — a removal a new invitation always
undoes has no `irreversible` — is not mocked: the route declares it in
`unreachable` with the reason, and the Design shows no state the real API never
answers (`turystack-harness` › `HRN-44`). Each of the three is mocked or declared, never both and
never neither, so the decision is still never absent. **[CTL-9]**

**CTL-10 — one controller, one folder, and its E2E outside `src`.**

A controller lives in its own folder, named after its resource:
`controllers/{audience}/{domain}/{resource}/{resource}.controller.ts`, with its
`{resource}.controller.contract.ts` (`CTL-12`) beside it and nothing else — no
`{resource}.controller.test.ts` (`TST-9`) and no e2e. Its E2E is
`apps/api/e2e/{audience}/{domain}/{resource}.e2e.test.ts`, the same path one
tree over: the suite that runs against a deployed stage is not part of the code
that is deployed, and one file per controller per audience mirrors the
controllers so the missing one shows. A flat folder of three files per resource
made twenty-five controllers seventy-five files in one directory, and the unit
spec beside each proved what only the e2e can. When the resource is an entity,
`{resource}` is the entity's folder name under
`domains/{domain}/src/entities/`, and a weak entity's is its whole name,
context included (`turystack-modeling-pattern` › `TAB-19`):
`controllers/console/shipping/shipping-label-sequence/`, never
`controllers/console/shipping/label-sequence/`;
`billing-catalog/product-price/`, never `billing-catalog/price/`.
`gate:contract-entity-name` refuses a folder that is the tail of a weak entity
of its domain. The owner's named resources of `CTL-2` are the only folders that
are no entity's: `profile/`, `otp/`, `platform-plan/`, `payment-method/`,
`storage/`, and `term/` beside `TermVersion`. **[CTL-10]**

**CTL-11 — a controller declares no schema.**

A `*.controller.ts` has no `z.` and no import of `zod`: every request, body,
query and response it names comes from the route contract beside it,
`./{resource}.controller.contract`. A shape written in the controller is one
the Design's mock and the contract's proof never see (`PRJ-6`). **[CTL-11]**

**CTL-12 — the route contract sits beside its controller, one to one.**

`apps/api/src/controllers/{audience}/{domain}/{resource}/{resource}.controller.ts`
has exactly one route contract, `{resource}.controller.contract.ts` in the same
folder — each route's `defineRoute`, its request and response and its mocks —
and every route contract has its controller beside it. Open either, and the
other is the file next to it, never a search. A contract per resource shared by
every audience while the controllers are per audience made `password`,
`verification` and `permission` live inside `security` and `role`, and a route
had to be hunted for. Entity schemas (`{entity}.schema.ts`) stay per domain, in
the domain, shared by every audience; the route contract picks from them.
**[CTL-12]**

**CTL-16 — an audience declares its own contract.**

A controller and its route contract import from their own audience only:
`controllers/backoffice/**` reads `controllers/backoffice/**`, the domain and
the libraries — never `controllers/console/**`. When the backoffice answers the
same body the console does, its `password.controller.contract.ts` declares its
own `changePasswordBody`, picked from the domain's entity schemas, word for word
the console's. Each audience is one API surface and one document: an import of
another audience's contract ties the two, so a change the console needs reaches
the backoffice unasked, and a schema could no longer be found by its address.
The repetition is the rule, not a smell to factor out. **[CTL-16]**

**CTL-17 — an action's outcome is said in one of the standard shapes.**

Most actions answer the record they changed. Some answer something else: where
the person goes next, that a code was sent, that the work will finish later, or
that it worked with a caveat. Each of those four outcomes has one shape for
every product, so the client reads it with one helper and never learns a new
field per endpoint:

```text
next step       next_action   { type: 'redirect', url }
                              { type: 'external_link', url, expires_at }
                              { type: 'challenge', kind, url, expires_at }
                              — only the types this route can reach; absent
                                when the flow ends (never null); an entity
                                may add a type of its own, with its own name
code sent       the body is a code dispatch
                              { channel, destination, expires_at, resend_available_at }
                              — destination masked; the client counts the resend down
work deferred   202 + an async operation
                              { operation_id, status, progress, poll, … }
                              — status queued | running | succeeded | failed;
                                poll is the read that follows it
caveats         warnings      [{ code, …values }] — catalogue codes, translated
                              like an error's, never a sentence
```

**A loose field is a second contract.** `redirect_to` beside the payload, a
`{ sent: true }`, a 202 with an empty body, a `message: 'Saved, but…'` — each
one is a shape a single endpoint invented, which the client has to special-case
and the next endpoint will spell differently. `{ sent: true }` says nothing the
status did not; the dispatch says where the code went, when it dies and when
the person may ask again, so the screen can count the resend down without a
timer of its own. A 202 without an operation leaves the client nothing to follow.

**Each route names only the steps it can reach, and every step is a model.**
A sign-in answers a `redirect` and nothing else; a payment that may ask for
3-D Secure answers `redirect | challenge`. A generic union of every step the
product knows makes the client handle, and its generated type promise, steps
that never arrive. Each step, the pending steps of `CTL-18`, the code
dispatch (with the channels the route sends by), the operation and the
warnings are named models in the document — the generated client types the
flow by them instead of reading an anonymous object.

**`next_action` and `required_actions` are there only when there is something.**
A flow that ends leaves `next_action` out; a session with nothing pending
leaves `required_actions` out. Never `null`, never `[]`: the key's presence is
the signal, one meaning per field.

**Warnings never block.** Something that forbids the action is a refusal — an
error with its code, or `blocking` in the impact read (`CTL-9`). A warning rides
a success: the write happened, and the person reads what to watch.

The OAuth sign-in answers the same shape. `nextActionResponseSchema` of
`@turystack/nestjs-oauth/contract` is `{ next_action }`, a `redirect` to the
client's callback with the code (a step-up `challenge` fits the same field
later). Its origins belong to the module: at boot, `OAuthModule.register`
lists the origin of `signInUrl` and the origin or private scheme of every
client's `redirectUri` through `allowRedirectOrigins`, and the schema reads
them on every parse. A product's sign-in route answers that schema, extended
only with the pending steps of `CTL-18` when it has them; no route declares a
`redirect_to`. **[CTL-17]**

**CTL-18 — a step the person still owes blocks the session with its own refusal.**

Some steps cannot be skipped: setting up the organization after sign-up,
accepting new terms, confirming a contact. While one is pending, every
authenticated route answers `403 access.required_action` with
`required_actions` — the same list, in the same shape, that the profile read
and the sign-in response carry. The list is ordered: the first item is the step
to open. Only the routes that serve the pending step, plus the ones a person
needs to leave or see who they are (profile, session, sign-out), are declared
as running while it is pending.

The refusal exists because a hidden menu is not a lock: a client that skips the
redirect, an old tab or a script reaches the API anyway, and each route would
otherwise decide on its own whether half-set-up accounts may use it. One check,
at the access boundary, answers the same everywhere. The kinds are a closed set
the product declares; the client maps each kind to the screen that resolves it.
**[CTL-18]**

**CTL-20 — who may call a route is said once, and its 401 and 403 follow.**

A route that asks for a session can answer `401`, and one that asks for a
permission can answer `403`. Both are part of the contract: the generated
client types them, the Design shows them and a test expects them. Nobody lists
them on a route. The guards and the contract read one object — the audiences
the access module is registered with — so what is declared is what is answered.

A route says something only when it is unlike its audience: public (a
sign-out), or a session that asks for no permission. A public route promises
neither refusal. Its own `401` and `403` — a wrong password, a workspace out of
scope — are declared as any other exception and add to the guard's.
**[CTL-20]**

**CTL-19 — a response is the resource itself, inline.**

A route answers the resource it read, created or changed at the root of the
body: its own fields at the top, each relation nested under its own name.

```text
✅  { store_id, name, …, location: { store_location_id, … } }
❌  { store: { store_id, name, … }, location: { … } }
```

An envelope of entities (`{ store, location }`) makes every reader unwrap a
different key per route, and the generated type of the route names no
resource. The outcome fields of `CTL-17` (`next_action`, `required_actions`,
`warnings`) ride beside the resource's fields; a list keeps its list envelope
(`{ data, meta }`, the page — never a bare `{ data }`). The one composite is the session's profile,
`GET <audience>/profile` — `user`, `organization`, `role`, `permissions` — which
describes a session, not one resource. **[CTL-19]**

**CTL-13 — a list a screen slices exposes its standard counts read.**

A screen that shows a number per slice of a list — a badge on each status tab,
a KPI card per state, the count beside each option of a status or boolean
filter — reads those numbers from the authority in **one call**. One list call
per tab with `limit=1` to read its total is N requests for one screen and N
chances to disagree; counting the rows already loaded counts one page, not the
set. Both are a second implementation of the list's filter, written by the
consumer. If the read does not exist yet, that is a contract blocker
(`ARC-CTR-5`), never a license to count in the consumer.

The shape is standard so it is never negotiated per feature:

```text
path         GET /{resources}/counts?by=<field>
query        by · a required enum of the list's sliceable fields — closed-set
             (status, kind) and boolean columns only
             + the list's own filters, search and tz — the same declaration,
             without sort and pagination
status       200 — always, every count zero included
body         { field, total, by: { <value>: n } }
             field   the `by` that was asked
             total   rows matching every filter but the `by` field's own
             by      one key per value of the field, zero included
permission   the list's permission, and the list's scope
```

Four properties carry the design:

**A count matches the list it labels.** `by[value]` is exactly the
`meta.total_items` the list answers with `<field>=value` and the same other
filters; `total` is the list without a filter on that field — the "All" tab.
The filter on the `by` field itself is not applied, so every tab keeps its
number while one of them is selected. Same scope, same soft-delete policy, same
grammar (`ARC-CTR-8`): the counts read cannot see a row the list cannot.

**`counts` is a noun, so it is a sub-resource** of the collection, like
`availability` (`CTL-8`); nothing is written, so it is never a custom method.
One route serves every sliceable field, keyed by `?by=`; a screen with two
dimensions makes one call per dimension, never one per value.

**`by` is an enum, and every value is a key.** The generated contract
publishes which fields can be sliced, and the response carries every value of
the field — zero included — so the consumer never guesses that a missing key
means none.

**A slice is a closed set, never free text.** Counts per value over a free-text
match — facets beside a search box, ranked by relevance — are the search
index's job (`16-search.md` › `SRC-5`). This read covers the enum, status and
boolean slices of the relational list, which the database answers exactly.
**[CTL-13]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| CTL-2 | Multiple surfaces with their own prefix/doc; the tag is the resource (singular), never the audience; multi-audience controllers in `controllers/{audience}/{domain}/{resource}/`, one per resource (`CTL-10`); webhooks in an isolated surface; each route's tag is the PascalCase name of an entity of the domain that owns the route (its controller's folder) — a screen that aggregates sources is a derived read of its main entity (`shipments/pickup-cards`, tagged `Shipment`); the exceptions are the owner's named ones — `Profile` on a path that starts with `profile`, `Otp`, `PlatformPlan`, `PaymentMethod`, `Storage`, and `Term` (the term of a kind derived from its versions, only beside `TermVersion`); the `auth` audience keeps the public paths of the sessionless flow (tag `Session`/`User`) and `webhooks` the provider-configured URL (tag `BillingWebhook`, provider in path and operationId) | constitutional | `gate:controller-tag` · `gate:route-tag-entity` · `manual` | Scenarios 1–4 |
| CTL-4 | Every protected route stacks surface-access + resource-permission with scope | constitutional | `gate:acl-coverage` | Scenarios 1–2, 4 / ❌ |
| CTL-5 | Endpoints ordered: GET → POST → PUT → PATCH → DELETE | constitutional | `gate:route-order` | Scenario 3 / (see 00-overview) |
| CTL-6 | Terse summary/description: action + noun; no scope qualifiers | constitutional | `gate:contract-text` | Scenarios 1–4 / ❌ |
| CTL-7 | Business action = custom method `:verb` in the path (`/invoices/:invoice_id:pay`), always POST, the verb one camelCase word or kebab-case words, letters only; params `{snake_case}` in the contract; a resource segment is kebab-case with its last word plural (`order-items`), never camelCase, snake_case, singular (unless a named singleton: `availability`, `impact`, `profile`, `profile/impact`) or opened by a verb of the table or the lifecycle; an entity's segment is its whole name, a weak entity's with its context (`shipping-label-sequences/{shipping_label_sequence_id}`, never `label-sequence`, `prices`, `locations` — `turystack-modeling-pattern` › `TAB-19`), the owner's named resources of `CTL-2` excepted (`terms` beside `TermVersion`, `otp`, `platform-plans`, `payment-methods`, `storage`), the id in the path the row's key — a weak entity's whole name + `_id` (`TAB-2`); the verb never becomes a segment — except on the auth surface: a public POST of the controller that injects the OAuth `OAuthService` (in the contract, a POST of the `auth` audience), and a provider's webhook endpoint (a POST on one kebab-case segment of the contract's `webhooks` audience: `stripe`, `app-store`); a plural nominalization stays `manual` | constitutional | `gate:route-shape` · `gate:contract-entity-name` · `manual` | Mechanism / ❌ |
| CTL-8 | A uniqueness rule is answered by `GET /{resources}/availability` (`field`/`value`/`exclude_{entity}_id?`), always `200`, with the same catalogue code the write throws and the permission of the write it guards; a filtered listing is never an availability check | constitutional | `manual` | Scenario 5 / ❌ |
| CTL-9 | Every action route (every custom method, every `DELETE` — on an item or a collection) declares `impact: 'read' \| 'none'`; `'read'` has the sibling `GET <target>/impact?action=<verb>` — a singleton sub-resource, `200`, the action's permission, exactly `ActionImpactSchema()` — whose required `action` enum holds the verb, with the mocks `default` · `notice` · `blocked` · `irreversible`, each of the last three either mocked or declared in `unreachable` with its reason; a `PATCH`/`PUT` state transition is not detectable and stays `manual` | constitutional | `gate:action-impact` · `gate:route-shape` · `manual` | Scenario 7 / ❌ |
| CTL-10 | A controller is a folder holding only `{resource}.controller.ts` + `{resource}.controller.contract.ts` under `controllers/{audience}/{domain}/{resource}/`; no `*.controller.test.ts` and no e2e in it — its E2E is `apps/api/e2e/{audience}/{domain}/{resource}.e2e.test.ts` (`TST-9`); an entity's `{resource}` is its folder name under `entities/`, a weak entity's whole name (`shipping-label-sequence/`, never `label-sequence/` — `turystack-modeling-pattern` › `TAB-19`); the owner's named resources of `CTL-2` excepted (`profile/`, `otp/`, `platform-plan/`, `payment-method/`, `storage/`, `term/` beside `TermVersion`) | constitutional | `gate:controller-folder` · `gate:contract-entity-name` | CTL-10 / ❌ |
| CTL-11 | A controller declares no schema: no `z.` and no `zod` import in `*.controller.ts`; it imports from the route contract beside it | constitutional | `gate:controller-contract-mirror` | Scenario 1 / ❌ |
| CTL-12 | Each controller has its route contract `{resource}.controller.contract.ts` beside it, and each route contract its controller; entity schemas stay per domain, in the domain | constitutional | `gate:controller-contract-mirror` | CTL-12 / ❌ |
| CTL-13 | A list whose screen shows per-slice counts (tabs, KPI cards, filter options) exposes `GET /{resources}/counts?by=<field>` — `by` an enum of its closed-set and boolean fields, the list's own filters/search/tz, the list's permission and scope, `200` with `{ field, total, by }` and every value a key; `by[value]` equals the list's total with `<field>=value`; the consumer never counts loaded rows nor makes one list call per slice; free-text facets stay the search's (`SRC-5`) | constitutional | `manual` | Scenario 8 / ❌ |
| CTL-14 | Every action route (custom method, `DELETE`) has its own permission, named for its verb (`order:cancel`, stored as `<audience>:<resource>.<action>`); never the resource's `update`/`read`/`write` nor another route's key, in any controller, a preview or a quote included; never named for another action of the same target, and a plain write never asks for a `read` or `list` key; the same method and path in `console` and `management` is one action and follows the catalogue. The impact read beside it is gated by the key of the action it previews, never the read: `@ACL({ byQuery: 'action', keys: { <verb>: <key> } })`, each verb's key the key of that verb's action route on the same target (`delete` → the `DELETE`, `update` → the `PATCH`/`PUT`, any other → `<target>:<verb>`), a verb with no action route refused, the map's verbs the query enum's; a value outside the map answers `400 validation.invalid_payload`, a key not held `403`. The person's own profile and sessions are self-service under `<audience>:profile.*`, which every role holds | constitutional | `gate:action-permission` · `manual` | Scenario 7 / ❌ |
| CTL-15 | Every route declares `operationId`: camelCase verb + resource, the verb from the verb table (`UC-13`) and the same verb its use-case or orchestrator carries (`listRoles`, `changeMemberRole`, `revokeInvitation`); unique within its audience and version — the document publishes it as written, `V<n>` appended above version 1, and the contract-wide key is `<audience>.<operationId>`; never derived from the path, never a bare verb; the resource is the entity's whole name, a weak entity's with its context (`getShippingLabelSequence`, never `getLabelSequence` — `turystack-modeling-pattern` › `TAB-19`), and the contract's export follows it (`shippingLabelSequenceConsoleRoutes`) | constitutional | `gate:route-operation-id` · `manual` | CTL-15 / ❌ |
| CTL-16 | An audience declares its own contract: a controller and its route contract import nothing from another audience's `controllers/{audience}/` folder; each audience picks its requests, responses and mocks from the domain's entity schemas in its own `{resource}.controller.contract.ts`, repeating another audience's declaration word for word when both answer the same shape — the repetition is the rule, never an import | constitutional | `gate:audience-imports` | CTL-16 / ❌ |
| CTL-17 | An action whose answer is not the record it changed answers one standard shape: the next step is `next_action` (`NextActionSchema([…])` — only the steps the route can reach, of `redirect` · `external_link` · `challenge` and the entity's own `NextActionVariantSchema`, absent when the flow ends, never `null`), a code sent is a `CodeDispatchSchema(channels)` body with the route's channels (channel, masked destination, `expires_at`, `resend_available_at`), deferred work is `202` with an `AsyncOperationSchema` body (`operation_id`, `status`, `poll`), caveats on a success are `warnings` (`WarningsSchema`, catalogue codes); every one of these is a named model (`.meta({ id })`), a project's own carrying its entity's name (`SCH-5`); never a hand-declared `redirect_to`, a `{ sent: true }`, a `202` without an operation, a caveat as a sentence, a union of every step, a `next_action: null` nor a `required_actions: []`; the OAuth sign-in answers it too, through `nextActionResponseSchema` | constitutional | `gate:action-outcome` · `gate:next-action-variants` · `manual` | CTL-17 / ❌ |
| CTL-18 | A step the person must take before using the product (organization setup, new terms) is a closed set of kinds the product declares, each a named model (`RequiredActionSchema(kind, { id })`, the list `RequiredActionsSchema([…], { id })`); the profile read and the sign-in response carry `required_actions` only while one is pending, ordered, the first to open, never empty; while one is pending every authenticated route answers `403 access.required_action` with the same list, from one check at the access boundary — only the routes declared to run while it is pending (the ones that resolve it, profile, session, sign-out) pass; the contract states both (`defineContract({ requiredActions })`, `allowRequiredActions` on the routes that run), so the document publishes the refusal as `RequiredActionException` | constitutional | `manual` | CTL-18 / ❌ |
| CTL-19 | A route answers the resource at the root of its body, its relations nested by name (`{ …store, location: { … } }`), never an envelope of entities (`{ store, location }`); the outcome fields of `CTL-17` ride beside it, a list keeps `{ data, meta }`, the page `REP-L1` requires; the one composite is `GET <audience>/profile` | constitutional | `gate:inline-resource` | CTL-19 / ❌ |
| CTL-20 | Every route that asks for a session declares `401 access.unauthorized` and `security`, every one that asks for a permission also `403 access.forbidden` (and `access.required_action` where `CTL-18` applies), derived and never written: `defineContract({ access })` receives the object `AccessModule.register({ audiences })` receives; a route unlike its audience says so — `access: 'public'` (`@Public()`), `access: 'session'` (`@Public()` beside `@Auth()`); a public route declares neither; the route's own codes add to them | constitutional | `gate:route-access` | CTL-20 / ❌ |
| CTL-L1 | Main schemas registered via `schemas:{}` on the controller decorator (reusable model in the docs) | stack lint | `gate:route-schemas` | Scenario 1 |
| CTL-L2 | DTOs live in the controller's `{resource}.controller.contract.ts` and derive from the domain's canonical schemas via `.pick`/`.extend`; the controller wraps them in `createRequestSchema` and declares no shape | stack lint | `grit:dto-from-schema` | Scenario 4 |
| CTL-L3 | A body or response field the entity has starts from the entity's schema — `organizationSchema.pick({ name: true })`, `organizationSchema.shape.name.meta(…)` — never redeclared with a schema of its own (`name: RequiredStringSchema(…)` beside `organizationSchema`); an input constraint the column needs (length, format, normalisation) lives in the entity schema, from `@turystack/fields`, so the contract inherits it; `@turystack/fields` or zod write only a field the entity lacks (`can`, `email_verified`, `current_password`); a narrower choice than the column pipes into the column's field (`z.enum(LOCALES).pipe(userSchema.shape.locale)`); queries, path parameters and headers are the query grammar's and the URL's | stack lint | `gate:contract-entity-fields` | Scenario 4 / ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows in this section is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-DEL-1` | The delivery boundary is thin. | the controller validates shape, injects scope and calls one use-case |
| `ARC-SEC-1` | Scope comes from the authenticated context. | `@AuthenticatedProfile()`, never `@Body`/`@Query` for scope |
| `ARC-SEC-3` | Authorization is operation plus resource. | `@ACL('resource:action', …)` with the resource context declared by the route |
| `ARC-ERR-2` | The code is stable and is the contract. | the availability read answers with the same catalogue code its write throws (`CTL-8`) |
| `ARC-CON-4` | Uniqueness is enforced by a constraint, not by a read. | the availability read is advisory and reserves nothing; the constraint decides at write time (`CTL-8`) |
| `ARC-CON-11` | A write that reaches other entities declares its blast radius, read from the authority. | `impact: 'read'` on the action route and `GET /{resources}/{id}/impact?action=<verb>` beside it (`CTL-9`) |
| `ARC-CTR-8` | One list grammar at every edge. | the counts read takes the list's own filter declaration and the use-case maps it like the list's (`CTL-13`) |
| `ARC-CTR-9` | The contract is the entity schemas and the routes beside their controllers. | the controller imports requests and responses from `./{resource}.controller.contract`, which picks from the domain's entity schemas |
| `ARC-CTR-11` | The real API equals its contract. | every `@Route` is declared by a `defineRoute`; the E2E setup compares the published OpenAPI before any case runs (`e2eConfig({ contract })`) |
| `ARC-CTR-12` | A route whose mocks fail declares its catalogue errors. | `defineRoute({ exceptions: [iamExceptions.roleInUse], mocks: { in_use: iamExceptions.roleInUse } })`, the class imported from the domain's package (`ARC-ERR-1`) and written as the mock, which answers its real status, code and message |
| `ARC-CTR-14` | A route writes only the mocks that depart from what it derives. | `defineRoute({ kind: 'update', … })` derives `default` from the response's examples, `denied`, a list's `empty` and one scenario per declared exception; `mocks` holds only a value the examples do not show or a scenario named for the screen (`error: iamExceptions.organizationNotFound`, a list's `many`), each a static value; `unreachable: { empty: '…' }` with its reason for one the route never answers |
| `ARC-CTR-15` | The Design's state is the mock runtime's, never a route's. | `serveContract` keeps one store per list route — seeded from the list's active scenario, read by the item `GET`, grown by the create, merged by an update or custom method, emptied by the delete or a `removes: true` custom method — and pages it; a `*.controller.contract.ts` imports no `ContractRows`, writes no `stored()`/`found()`/`acme*()` builder and reads no `store` |


---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack · Zod)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **The examples are written as the code is** (`PRJ-13`): no law id and no explaining comment inside a ✅ block — the prose around it explains; a one-line caption names the file. A ❌ block names the id it violates as its label.

**Mechanisms per rule (NestJS · @turystack):**

- **ARC-DEL-1** — `@Inject(CreateOrderUseCase)`; the route handler calls `useCase.execute(input)` (typically 1 route → 1 use-case, or 1 orchestrator when the operation composes several); the controller never injects a table's repository (`@InjectRepository`), `DatabaseService` or an adapter. There is never a business-rule `if`/`throw` nor `@Transactional` in the controller.
- **CTL-2** — `@Controller({ path, prefix, tag, schemas? })` from `@turystack/nestjs-server`; `prefix` defines the **project** (`app`, `console`, `internal`). Each project goes into the `projects` array of `Server.create` and gets its own OpenAPI document + Scalar reference (`/{globalPrefix}/v1/{prefix}/openapi` · `/reference`). Single-project API: no `prefix`, controllers in `src/controllers/{domain}/{resource}/`; multi-project: `src/controllers/{project}/{domain}/{resource}/`, one controller per resource and one folder per controller (`CTL-10`). The `tag` is the resource, singular (`Order`, `Profile`), never the project again — `gate:controller-tag` refuses a tag equal to the `prefix` or to the audience folder, and a multi-project controller filed directly under `controllers/{project}/`. `gate:route-tag-entity` reads the `tag` of each `defineRoute` (the options object's own key; a `tag:` in a mock is data) and refuses one that is not an entity of the owning domain — a class `domains/<domain>/src/database.tables.ts` registers (`entity: Invoice`), or, for a domain with no such file (DynamoDB), a `domains/<domain>/src/entities/<kebab>/` folder in PascalCase — with the owner's named exceptions of its `NAMED_RESOURCES` accepted (`Profile` only on a path that starts with `profile`; `Otp`, `PlatformPlan`, `PaymentMethod`, `Storage`; `Term` only where the owning domain has `TermVersion`); its finding names the operationId, the tag and the accepted entities. Webhooks in their own surface stay `manual`.
- **ARC-SEC-1** — `@AuthenticatedProfile() profile: AccessProfile` (from `@turystack/nestjs-access`) extracts the authenticated scope; the client surface injects `profile.user_id`/`profile.organization_id` explicitly into the use-case input; a route scoped to a workspace declares the context in `@ACL('resource:action', (request) => ({ workspaceId: request.params.workspace_id }))` — the access lib cross-checks the declared context against the conditions of the profile's role; the internal surface calls its own across-organizations use-case, where `organization_id` is an optional filter in the query schema — never an optional scope on the client's use-case (`SCP-6`).
- **CTL-4** — `@Auth()` at the class level (fully protected controller) **and** `@ACL('resource:action', contextCallback?)` per route — `@ACL` already stacks authentication + permission check. In a controller with a public/protected mix, omit `@Auth` from the class and apply it per route. A deliberately public route declares `@Public()` from `@turystack/nestjs-access`; it adds no guard, it records the decision.
- **CTL-14** — `@ACL('console:order.cancel')` on `':order_id::cancel'`, `@ACL('console:order.delete')` on the `DELETE`, and the impact read beside them takes the map of `@turystack/nestjs-access`: `@ACL({ byQuery: 'action', keys: { cancel: 'console:order.cancel', delete: 'console:order.delete' } })` on `':order_id/impact'`, its second argument (`{ requireOrganization: true }`, a context callback) unchanged. The `AclGuard` reads `action` from the query before any pipe and checks the key it names; a missing value, a repeated one or one outside the map is `AccessInvalidChoiceException` — `400 validation.invalid_payload` with the same `errors[]` the route's `z.enum` would answer — so the map's verbs and the query's enum are one set. The map is checked when the class is declared (no parameter, no key, a blank key stop the boot); `aclPermissionsOf(metadata)` lists every key a route may check. A key is written `PERMISSION.<audience>.<resource>.<verb>` or as its literal string. `gate:action-permission` reads each controller: an action route whose `@ACL` names `read`, `update` or `write`, or a key another route asks for, is a finding; on the impact read, a fixed key must be an action route's key on the same target, and each verb of a map must name an action route of that target and carry that route's key — a verb with no route is a dead verb. The key a role holds is that verb's, in the `<audience>:<resource>.<action>` form `IAM-5` gives it, so a role grants it alone.
- **CTL-15** — `defineRoute({ operationId: 'revokeInvitation', method: 'POST', path: 'invitations/{invitation_id}:revoke', … })`. `defineRoute` refuses a missing `operationId` and one outside the grammar (lower camelCase, letters only, a verb of the table or of the domain allowlist `UC-13` declares — the skill's, plus the lifecycle verbs the project declares in its root `package.json` › `turystack.lifecycleVerbs` — then a resource); `defineContract` refuses two routes with one `operationId` in the same audience and version. `contractDocument(contract, audience)` publishes it as written in `openapi/<audience>.json` — each web app generates its own `~sdk` from its audience's document (`react-query-sdk.config.ts` reads `../api/openapi/<audience>.json`), so `getProfile` in the console and in the backoffice never meet in one SDK — and the scenario tag and the blueprint's operation page are keyed `<audience>.<operationId>` (`@console.getProfile:empty`), where the audiences do meet. `gate:route-operation-id` reads the same statically in every route contract — a declared multi-word verb whole (`HandOver` opens `handOverShipment`; `hand` alone does not) — and refuses a path-shaped hook name (`use(Get|Post|Put|Patch|Delete)<Audience>…`) in an app's sources.
- **CTL-5** — ordering convention (see `00-overview`).
- **CTL-6** — `@Route({ summary: 'Create Order', description: 'Creates an order.' })`; never "Creates an order in the organization catalogue."
- **CTL-7** — turystack syntax in `@Route`: the verb comes in with **`::`** — `@Route({ method: 'POST', path: ':invoice_id::pay', ... })` matches `POST /invoices/inv_00VU7AjLMk96028EQJZ9FP4X:pay` and extracts `invoice_id`; collection custom methods work the same (`'reports::generate'`). A verb of more than one word is kebab-case, as the URL spells it — `'session::sign-out'` matches `POST /console/session:sign-out`. The whole `resource::verb` is the route's own `path`: Nest joins a controller `path` to the route's with a slash, so a controller `path: 'session'` with `'::sign-out'` serves `session/:sign-out`. The decorator internally converts it to the escape the Express 5 path matcher requires (`\:` — the documented NestJS 11 pattern for reserved characters) and **validates at boot**: `::` with a method other than POST throws `[Route] custom method path '...' requires method POST`. No escape ever appears in project code. A singleton sub-resource read or changed in place on its owner is a singular noun — `availability`, `profile` — and `gate:route-shape` knows them by name, `profile/impact` included; any other singular segment is a verb. A collection segment is kebab-case and ends plural (`order-items`): the gate refuses camelCase, snake_case, a hyphenated segment whose last word is singular and one opened by a verb of the table or the skill's lifecycle allowlist, and in the contract skips a POST on one kebab-case segment of the `webhooks` audience — a provider's endpoint. The gate reads every `@Route` through the class, whatever the order of its options, and skips a route only when it is on the auth surface — the three facts above, read from the imports, the constructor and the decorators; a `path` it cannot read as a literal is a finding, not a skip. Any `::` is read as a custom method, whatever its verb: `':order_id::mark_paid'` on a `PATCH` is refused for its verb and its method, never read as a param. The gate reads every `defineRoute` of the route contracts the same way, its path translated (`orders/{order_id}:cancel` is `orders/:order_id::cancel`) and each `{param}` held to snake_case; there the auth surface is the POSTs of the `auth` audience. `defineRoute` refuses at load what the path alone shows — a non-POST custom method, a verb outside the grammar, a param outside `{snake_case}`, an empty segment, a `:` before the last segment; a verb written as a segment (`orders/{order_id}/cancel`) is the gate's, since telling it from a resource needs the singular/plural reading and the auth surface.
- **CTL-8** — `@Route({ method: 'GET', path: 'availability', summary: 'Get Product Availability' })`, first in the controller under `CTL-5`. The request schema declares `field: z.enum(...)` built from the entity's unique keys and `exclude_{entity}_id` optional (`CTL-L2`); the query use-case is `Get{Entity}AvailabilityUseCase` (`UC-1` — a query is a use-case too) and persistence stays a data verb, `exists({ where })` on the table's repository (`REP-1`). The reason is built from **the same catalogue class the write throws** — `new productExceptions.nameAlreadyExists({ name })` read for its `code`/`message` instead of being thrown — which is what makes drift between the two impossible. The permission is the write's: `@ACL('product:create')` on the create surface, `@ACL('product:update')` where it guards an edit. A public surface adds an abuse limit the project chooses — at the edge first (proxy, API Gateway), `@RateLimit` of `@turystack/nestjs-rate-limit` when the edge cannot tell the people apart (`ARC-CON-12`, `11-security.md` › *Adjacent concerns*).
- **CTL-9** — in the contract, `defineRoute({ method: 'POST', path: 'orders/{order_id}:cancel', impact: 'read', can: 'guarded', … })`; `defineRoute` refuses an action route without `impact` — an item's without `can` too (`ENT-9`) — refuses `can` on a collection's action (`orders:bulk-cancel`, `DELETE orders`, `session:sign-out` with `impact: 'none'`), and refuses either decision on a route that is no action (a step of the auth surface, `sign-in`; plain CRUD), pointing to the custom method. `defineContract` refuses `impact: 'read'` with no `GET <target>/impact` in the same audience and version, or one whose `action` enum lacks the verb, and two verbs on one target that key the same. `defineRoute` refuses an impact read that is not a `GET`, answers other than `200`, lacks one of the mocks `default` · `notice` · `blocked` · `irreversible` that `unreachable` does not declare — or declares one both ways, with no reason, or `unreachable` on a route that is no impact read — takes no required `action` enum of snake_case verbs, or answers anything but `ActionImpactSchema()` of `@turystack/fields` — compared by JSON Schema type, key by key, a union refused. `contractDocument` publishes the decision as `x-impact` on the operation, which the docs show. In the controller the read is `@Route({ method: 'GET', path: ':order_id/impact' })` — `impact` is a singleton `gate:route-shape` knows, GET only — guarded by the action's `@ACL` (`order:cancel`, not `order:read`); its query use-case is `Get{Entity}ImpactUseCase`, in the target's context, which reads what the action reaches in one statement through the context's repository — `with` the relations it reaches, only the `columns` the sample shows (`UC-8`, `UC-9`, `REP-1`) — and samples at most `ACTION_IMPACT_SAMPLE_MAX`. `blocking[].code` is built from the same catalogue class the write throws, read for its `code` (`CTL-8`'s move). `gate:action-impact` reads the same decisions statically in the route contracts, matching the sibling by audience and version and the impact read's response against `ActionImpactSchema()`; a route whose options are spread or not written out, or a schema it cannot follow three definitions deep, is counted as unread, never judged.
- **CTL-13** — in the route contract, the list's filter keys are one shape (`orderFilterShape`, `02-schemas.md` › Scenario 5); the list's query is that shape plus `sort` and `pagination`, the counts query is that shape plus `by: z.enum([...])` of the sliceable fields, both through `QuerySchema` (`SCH-L3`). The response is `CountsResponseSchema('<field>', <the field's enum schema>)` of `@turystack/fields` — `{ field, total, by }` with `field` the literal and every value of the enum a required key of `by`, a boolean's as `z.enum(['true', 'false'])` — named by the contract with `.meta({ id })`; several sliceable fields make it a `z.discriminatedUnion('field', …)` of one per field. In the controller, `@Route({ method: 'GET', path: 'counts' })` under the list's `@ACL('order:read')`, declared before the item `GET` so `counts` is never read as an `order_id`; the scope comes from the profile, as the list's. The query use-case is `Count{Entities}UseCase` (`UC-1`); it maps `by` and each filter to its column with the list's `COLUMN` map and calls `countBy` on the table's repository (`05-repositories.md` › *Lists*, `REP-1`) — never `findPage` per value, never `query()` with a hand-written `GROUP BY` (`REP-L1`).
- **CTL-L1** — `@Controller({ schemas: { Order: { schema: orderResponse }, OrderStatus: { schema: orderStatusSchema }, OrderIdentity: { schema: orderIdentitySchema } } })` — registers the domain's main schemas as named models in the OpenAPI document; never anonymous inline.
- **CTL-L2** — `cancelOrderBody`, `orderResponse` and the rest are declared in the route contract beside the controller, `{resource}.controller.contract.ts` (`CTL-12`), derived from the domain's entity schema with `.pick` / `.extend` (`ARC-CTR-10`), and the controller imports them from `./{resource}.controller.contract`: `const cancelOrderRequest = createRequestSchema({ body: cancelOrderBody })`. A controller folder holds no `*.schemas.ts`. The 200/201 schema of a `@Route` is enforced, not only documented: the handler's result is parsed against the schema of the status the response really has, before the blacklist and the `fields` projection. Keys the schema does not name are stripped, and a result it refuses is a 500 that logs the route, the status and the issue codes, never a value or a path. In a `z.union([A, B])` with A a subset of B, the fields only B names are stripped: order from the widest. `@Res()` without `passthrough`, a 204 and a `StreamableFile` are left alone; an entity and a `Date` work as they are. A field the **user types** is declared with `@turystack/fields` rather than picked as-is — the entity schema types what a row holds, and a row never holds `'   '` (`SCH-9`, `SCH-L5`). A list's query is `QuerySchema({...})` (`SCH-L3`) and its response `PaginatedResponseSchema(orderResponse)` from `@turystack/query-dsl` — the same `meta` `findPage` returns.
- **CTL-10** — `gate:controller-folder` refuses a `*.controller.ts` whose folder is not named after it, and any `*.controller.test.ts`; `gate:e2e-outside-src` refuses an e2e under `src/` (`TST-18`), and `gate:controller-e2e` a controller with no `e2e/{audience}/{domain}/{resource}.e2e.test.ts` (`TST-7`).
- **CTL-16** — `gate:audience-imports` refuses a file of `apps/*/src/controllers/<audience>/` that reaches another audience's folder of the same app — `import … from`, `export … from`, `import()`, `require()`, through `@/controllers/…` or a relative path. The generator writes each audience's copy itself (`turystack create`, `add audience`): the same `.meta({ id })` in two audiences is one component per document, and the two copies publish the same shape.
- **CTL-17** — the four shapes come from `@turystack/fields`, written in the route contract's response like any field the entity lacks (`CTL-L3`), each a named model the document publishes and the generated client types. The next step lists the steps the route can reach: `next_action: NextActionSchema([RedirectNextActionSchema()]).optional()` is the `RedirectNextAction` itself; two or more are a union with a name of its own, `NextActionSchema([RedirectNextActionSchema(), ChallengeNextActionSchema()], { id: 'PaymentNextAction' })`; a step of the entity's own is `NextActionVariantSchema('inspection_required', { inspection_id: … }, { id: 'ShipmentInspectionRequiredNextAction' })` in the entity's schema file. A `redirect` is a path of the app (`/organization/setup`); an absolute URL passes only when its origin is listed, `RedirectNextActionSchema({ origins: [CONSOLE_ORIGIN] })`, and a redirect that reads differently from another in the same document takes its own `id` — the sign-in's `RedirectNextAction` holds the clients' callbacks, so a path-only redirect in the `auth` audience is named for its flow (`RedirectNextActionSchema({ id: 'EmailChangeRevertRedirectNextAction' })`), or the document refuses the second shape under one name. The field is `.optional()`, never `.nullable()`: the handler leaves it out when the flow ends. A code sent answers `CodeDispatchSchema(channels)` as the whole body with the channels that route sends by — `['email']` is `EmailCodeDispatch` unless the entity names it (`CodeDispatchSchema(['email'], { id: 'OtpEmailDispatch' })`); deferred work declares `status: 202` with `AsyncOperationSchema()` (`AsyncOperation`), and the operation's `poll` is the path of its own `GET` (`GET /exports/{export_id}`), which answers the same shape until `status` is `succeeded` or `failed`; a success with caveats adds `warnings: WarningsSchema()` (`Warnings` of `Warning`), each `code` built from a catalogue the way an error's is (`ARC-ERR-1`). Re-describing a named schema (`.meta({ description })`) keeps its name: the document writes a `$ref` to it; giving it the same `id` again is refused by the converter. The sign-in answers `nextActionResponseSchema` of `@turystack/nestjs-oauth/contract` — `{ next_action: RedirectNextActionSchema({ origins: redirectOrigins }) }`, the `RedirectNextAction` — extended with the pending steps when the product has them (`nextActionResponseSchema.extend({ required_actions: organizationRequiredActionsSchema.optional() }).meta({ id: 'SignInResponse' })`, `CTL-18`), and the controller wraps the URL `completeAuthorization` returns as `{ next_action: { type: 'redirect', url } }`; the origins are the ones `OAuthModule.register` gave `allowRedirectOrigins` at boot (the `signInUrl`'s origin, each client `redirectUri`'s origin or private scheme, as `br.com.acme.customer:`), resolved on every parse, so a callback the module did not register fails the response instead of reaching the browser. `gate:action-outcome` refuses, in a route contract or a domain schema, a `redirect_to` or a `sent` key declared by hand, a `202` answered by anything but `AsyncOperationSchema()`, a `next_action` declared `.nullable()` and a `next_action: null` or `required_actions: []` answered; `gate:next-action-variants` refuses the old generic `NextActionSchema()`, a route listing every built-in step, and a step or pending kind declared without an `id`; whether a sentence in a success body is a caveat stays `manual`.
- **CTL-18** — the domain declares its kinds once, `export const REQUIRED_ACTION_KINDS = ['organization_setup', 'accept_terms'] as const` beside the user entity, each kind is a named model of the entity that owns it, `organizationSetupRequiredActionSchema = RequiredActionSchema('organization_setup', { id: 'OrganizationSetupRequiredAction' })` (a kind that needs data declares it in `shape`), and the profile read and the sign-in response carry `required_actions: RequiredActionsSchema([organizationSetupRequiredActionSchema], { id: 'OrganizationRequiredActions' }).optional()` of `@turystack/fields` — with several kinds the item is a union with its own `itemId`. The list is never empty: the handler spreads the key only while a step is pending (`...(pending.length > 0 ? { required_actions: pending } : {})`), and the profile of a session with nothing pending has no `required_actions`. The sign-in route is `@Public()`, so no guard resolves the list there: its orchestrator injects `AccessRequiredActionsService` and calls `resolve(profile)` with the profile it just signed in. The list `@RequiredActions()` hands a handler is the one read when the request began; the route that resolves a step answers the list read again after its write. `AccessModule.register({ requiredActionsResolver })` of `@turystack/nestjs-access` takes a class whose `resolveRequiredActions(profile)` returns the list from what the profile resolver already loaded (no second query); `AuthGuard` resolves it once per request and refuses with `RequiredActionError` of `@turystack/exceptions` (`403 access.required_action`, `required_actions` in the body). A route that runs while a step is pending says so: `@AllowRequiredActions()` on profile, session and sign-out; `@AllowRequiredActions('organization_setup')` on the routes that resolve that kind — refused while another kind, one it does not list, is pending, so the order the resolver returns is the order the person follows. The profile read takes the list with `@RequiredActions()` instead of resolving it again. A `@Public()` route never authenticates and is never checked. The contract says the same: `defineContract({ requiredActions: { audiences: ['console'], schema: organizationRequiredActionsSchema } })` and `allowRequiredActions: true` (or the kinds a route serves, `['organization_setup']`) on the routes whose handler carries `@AllowRequiredActions`, so each other route of those audiences publishes its `403` as `RequiredActionException` — `Exception` with the same `required_actions` model — and every `429` as `RetryAfterException` (`retry_after`, `retry_at`).
- **CTL-20** — `defineContract({ access: AUDIENCE_ACCESS, routes })` in `apps/api/src/contract/contract.ts`, the constant of the iam domain that `AccessModule.register({ audiences: AUDIENCE_ACCESS })` receives. `contractDocument` publishes the refusals, `security` and `x-access`; `Server.create` publishes the same from the decorators, and the E2E setup refuses to run on the drift `access`. The Design serves them as the scenarios `unauthorized` and `denied`, which ask for no E2E of their own unless the route's `kind` derives `denied`. There is no guard for an optional session: a route with only `@Public()` never reads the token, so it answers no `401`. `gate:route-access` refuses a contract with no `access`, one given another object, and a `defineRoute` whose `access` is not what its controller's `@ACL`/`@Auth`/`@Public` enforce; the routes a library mounts declare their own. A project's own refusal of the guard — the organization a `requireOrganization` route asks for, a workspace out of the session's scope — is not visible to the contract, so the route lists it in `exceptions`.
- **CTL-19** — the response schema is the entity's read schema extended with its relations, never a `z.object` of entity schemas: `export const createdStoreResponse = storeItem.extend({ location: storeLocationSchema.pick({ store_location_id: true, … }) }).meta({ id: 'CreatedStore' })`, and the outcome fields extend it in turn (`createdStoreResponse.extend({ required_actions: organizationRequiredActionsSchema.optional() })`). The handler and the mock answer `{ ...store, location }`. `gate:inline-resource` reads each `defineRoute` and refuses a `response` whose root keys, outcome fields aside, are all entity schemas named by their key (`store: storeItem`, `locations: z.array(storeLocationResponse)`), except `GET profile`.
- **CTL-11, CTL-12** — `gate:controller-contract-mirror` refuses `z.`/`zod` in a controller, a controller with no `{resource}.controller.contract.ts` beside it, and a route contract with no controller beside it. `createRequestSchema` in the controller is the transport wrapping a contract schema, not a schema of its own.
- **Lists** (`ARC-CTR-8`, `REP-L1`) — every collection a route answers is a page: `QuerySchema` (+ its filters and the `sort` allow-list) at the edge, `PaginatedResponseSchema(item)` as the response, `findPage` in the use-case — never a bare array nor `{ data }` without its `meta`, whatever the method (a create of several rows answers its page too). A small join of ONE item (`invoice.lines`, `product.photos`) stays embedded in that item. `gate:list-paginated` reads every `2xx` response of `apps/api/openapi/<audience>.json`. The controller passes the scope from the profile and `request.query` whole; the use-case returns the `PaginatedResponse` of `findPage`, and the controller returns it untouched. No remapped `meta`, no `items`/`total` of its own (Scenario 6). A list of an entity with guarded actions pages the item's response, so every row carries `can` (`ENT-9`); its per-slice counts are the counts read beside it (`CTL-13`, Scenario 8).

### ✅ How to do it

**Scenario 1 — protected route, injects the use-case, terse summary, schemas in OpenAPI; one folder, its route contract beside it, no `z.`:** `[ARC-DEL-1, CTL-4, CTL-6, CTL-10, CTL-11, CTL-12, CTL-L1]`
```typescript
// apps/api/src/controllers/console/billing/invoice/invoice.controller.ts
import { invoiceIdentitySchema, invoiceStatusSchema } from '@acme/billing'

import {
  createInvoiceBody,
  invoiceResponse,
} from './invoice.controller.contract'

const createInvoiceRequest = createRequestSchema({ body: createInvoiceBody })

@Controller({
  path: 'invoices',
  prefix: 'console',
  tag: 'Invoice',
  schemas: {
    Invoice: { schema: invoiceResponse },
    InvoiceStatus: { schema: invoiceStatusSchema },
    InvoiceIdentity: { schema: invoiceIdentitySchema },
  },
})
@Auth()
export class InvoiceConsoleController {
  constructor(@Inject(CreateInvoiceUseCase) private readonly createInvoiceUseCase: CreateInvoiceUseCase) {}

  @Route({ method: 'POST', path: '', summary: 'Create Invoice', description: 'Creates an invoice.' })
  async create(@Request(createInvoiceRequest) request: RequestInput<typeof createInvoiceRequest>) {
    return this.createInvoiceUseCase.execute(request.body)
  }
}
```

Its route contract is the file beside it, `invoice.controller.contract.ts`
(`CTL-12`).

**Scenario 2 — resource authorization with the scope declared in the ACL:** `[ARC-SEC-1, CTL-4]`
```typescript
@Route({ method: 'GET', path: 'workspaces/:workspace_id/invites', summary: 'List Invites', description: 'Lists invites.' })
@ACL('invite:read', (request) => ({ workspaceId: request.params.workspace_id }))
async list(
  @AuthenticatedProfile() profile: AccessProfile,
  @Request(listInvitesRequest) request: RequestInput<typeof listInvitesRequest>,
) {
  return this.listInvitesUseCase.execute({ organization_id: profile.organization_id, query: request.query })
}
```

**Scenario 3 — client API: scope injected from `@AuthenticatedProfile`, never from the input:** `[ARC-SEC-1, CTL-4, CTL-5]`
```typescript
@Controller({ path: 'orders', prefix: 'app', tag: 'Order' })
@Auth()
export class OrderAppController {
  constructor(
    @Inject(ListOrdersUseCase) private readonly listOrdersUseCase: ListOrdersUseCase,
    @Inject(CreateOrderUseCase) private readonly createOrderUseCase: CreateOrderUseCase,
  ) {}

  @Route({ method: 'GET', path: '', summary: 'List Orders', description: 'Lists orders.' })
  async list(
    @AuthenticatedProfile() profile: AccessProfile,
    @Request(listOrdersRequest) request: RequestInput<typeof listOrdersRequest>,
  ) {
    return this.listOrdersUseCase.execute({ query: request.query, user_id: profile.user_id })
  }

  @Route({ method: 'POST', path: '', summary: 'Create Order', description: 'Creates an order.' })
  async create(
    @AuthenticatedProfile() profile: AccessProfile,
    @Request(createOrderRequest) request: RequestInput<typeof createOrderRequest>,
  ) {
    return this.createOrderUseCase.execute({
      ...request.body,
      organization_id: profile.organization_id,
    })
  }
}
```

**Scenario 4 — same resource, three projects (app / console / internal):** `[CTL-2, ARC-SEC-1, CTL-4, CTL-L2]`
```typescript
// main.ts
Server.create(AppModule, (config) => ({
  port: config.get('PORT'),
  title: 'Acme API',
  description: 'Acme backend',
  docs: { provider: 'scalar' },
  projects: [
    { name: 'app', title: 'App API', prefix: 'app' },
    { name: 'console', title: 'Console API', prefix: 'console' },
    { name: 'internal', title: 'Internal API', prefix: 'internal' },
  ],
}))
```

```typescript
@Controller({ path: 'orders', prefix: 'app', tag: 'Order' })
@Auth()
export class OrderAppController {
  @Route({ method: 'GET', path: '', summary: 'List Orders', description: 'Lists orders.' })
  async list(
    @AuthenticatedProfile() profile: AccessProfile,
    @Request(listOrdersRequest) request: RequestInput<typeof listOrdersRequest>,
  ) {
    return this.listOrdersUseCase.execute({ query: request.query, user_id: profile.user_id })
  }
}

@Controller({ path: 'orders', prefix: 'console', tag: 'Order' })
@Auth()
export class OrderConsoleController {
  @Route({ method: 'GET', path: '', summary: 'List Orders', description: 'Lists orders.' })
  @ACL('order:read')
  async list(
    @AuthenticatedProfile() profile: AccessProfile,
    @Request(listOrdersRequest) request: RequestInput<typeof listOrdersRequest>,
  ) {
    return this.listOrdersUseCase.execute({
      organization_id: profile.organization_id,
      query: request.query,
    })
  }
}

@Controller({ path: 'orders', prefix: 'internal', tag: 'Order' })
@Auth()
export class OrderInternalController {
  @Route({ method: 'GET', path: '', summary: 'List Orders', description: 'Lists orders.' })
  @ACL('order:read')
  async list(
    @Request(listOrdersInternalRequest) request: RequestInput<typeof listOrdersInternalRequest>,
  ) {
    return this.listOrdersAcrossOrganizationsUseCase.execute({ query: request.query })
  }
}
```

Each project in the `projects` array gets its own prefix, OpenAPI document and
Scalar reference. The app forces the scope from `@AuthenticatedProfile`; the
console adds the resource permission with `@ACL` and takes the session
organization's scope; the internal surface has no forced scope, so it calls
its own use-case — reading every tenant is a choice its name states, never the
console's use-case with the scope left out (`SCP-6`). There `organization_id`
is an optional filter the operator chooses (`?organization_id=org_…,org_…`), and
the query is the list's own shape one filter wider, never a second grammar for
status, sort or page (`SCH-L3`, `ARC-CTR-8`); the controller's transport wraps
it (`CTL-L2`):

```typescript
// apps/api/src/controllers/internal/sales/order/order.controller.contract.ts
export const listOrdersAcrossOrganizationsQuerySchema = QuerySchema({
  ...listOrdersQueryShape,
  organization_id: IdsSchema(),
})
```

```typescript
// apps/api/src/controllers/internal/sales/order/order.controller.ts
const listOrdersInternalRequest = createRequestSchema({
  query: listOrdersAcrossOrganizationsQuerySchema,
})
```

**Scenario 5 — availability read for a uniqueness rule:** `[CTL-8, CTL-5, CTL-4, CTL-L2, ARC-SEC-1]`
```typescript
// apps/api/src/controllers/app/catalog/product/product.controller.contract.ts
import { RequiredStringSchema } from '@turystack/fields'

export const productUniqueFieldSchema = z.enum(['name', 'sku'])

export const getProductAvailabilityQuerySchema = z.object({
  field: productUniqueFieldSchema,
  value: RequiredStringSchema(),
  exclude_product_id: productSchema.shape.product_id.optional(),
})

export const productAvailabilitySchemaResponse = z.object({
  available: z.boolean(),
  field: productUniqueFieldSchema,
  value: z.string(),
  reason: z
    .object({ code: z.string(), message: z.string() })
    .optional(),
})
```

`field` is the enum of what is actually unique, so the consumer cannot probe a
field with no constraint behind it. `value` is a `RequiredStringSchema`, since
`z.string().min(1)` would probe availability for `'   '` (`SCH-L5`), and
without `exclude_product_id` every edit form collides with its own record.
Availability is a `GET`, so it leads the controller (`CTL-5`), and it carries
the permission of the write it guards, never `product:read` (`CTL-8`):

```typescript
// apps/api/src/controllers/app/catalog/product/product.controller.ts
const getProductAvailabilityRequest = createRequestSchema({
  query: getProductAvailabilityQuerySchema,
})

@Route({
  method: 'GET',
  path: 'availability',
  summary: 'Get Product Availability',
  description: 'Checks whether a unique product value is available.',
})
@ACL('product:create')
async availability(
  @AuthenticatedProfile() profile: AccessProfile,
  @Request(getProductAvailabilityRequest) request: RequestInput<typeof getProductAvailabilityRequest>,
) {
  return this.getProductAvailabilityUseCase.execute({
    ...request.query,
    organization_id: profile.organization_id,
  })
}
```

The catalogue holds one entry per unique field, declared once (`ARC-ERR-1`,
`ERR-L1`), and the query is a use-case too (`UC-1`), in the product's context.
It asks the table's repository a data verb, scoped by the profile (`REP-1`,
`ARC-SEC-1`), and builds the reason from the same catalogue class the create
and the update throw — read, not thrown — so the warning and the refusal cannot
drift (`ARC-ERR-2`):

```typescript
// domains/catalog/src/support/catalog.exceptions.ts
builder.module('product', { conflict: ['name_already_exists', 'sku_already_exists'] })
```

```typescript
// domains/catalog/src/use-cases/product/get-product-availability/get-product-availability.ts
const CONFLICT_BY_FIELD = {
  name: productExceptions.nameAlreadyExists,
  sku: productExceptions.skuAlreadyExists,
}

export class GetProductAvailabilityUseCase {
  constructor(
    @InjectRepository('product') private readonly productRepository: Repository<'product'>,
  ) {}

  async execute(input: GetProductAvailabilityInput) {
    const valueTaken = await this.productRepository.exists({
      where: (fields, { and, eq, ne }) =>
        and(
          eq(fields.organization_id, input.organization_id),
          eq(fields[input.field], input.value),
          input.exclude_product_id ? ne(fields.product_id, input.exclude_product_id) : undefined,
        ),
    })

    if (!valueTaken) {
      return { available: true, field: input.field, value: input.value }
    }

    const conflict = CONFLICT_BY_FIELD[input.field]({ [input.field]: input.value })

    return {
      available: false,
      field: input.field,
      value: input.value,
      reason: { code: conflict.code, message: conflict.message },
    }
  }
}
```

> Taken answers `200` with `available: false` — never a `409`. In the consumer, an
> error status is indistinguishable from a dead network, and the frontend has to
> tell the two apart to decide whether the submit is blocked
> (`turystack-frontend-pattern` › `COM-10`).

**Scenario 6 — list endpoint: query schema → use-case → `findPage`, the page returned untouched:** `[ARC-CTR-8, ARC-DEL-1, ARC-SEC-1, CTL-4, CTL-L2, SCH-L3]`

```typescript
// apps/api/src/controllers/console/sales/order/order.controller.contract.ts
import { PaginatedResponseSchema } from '@turystack/query-dsl'

export const listOrdersSchemaResponse = PaginatedResponseSchema(orderResponse)
```

```typescript
// apps/api/src/controllers/console/sales/order/order.controller.ts
@Route({
  method: 'GET',
  path: '',
  summary: 'List Orders',
  description: 'Lists orders.',
  responses: { 200: listOrdersSchemaResponse },
})
@ACL('order:read')
async list(
  @AuthenticatedProfile() profile: AccessProfile,
  @Request(listOrdersRequest) request: RequestInput<typeof listOrdersRequest>,
) {
  return this.listOrdersUseCase.execute({
    organization_id: profile.organization_id,
    query: request.query,
  })
}
```

The query is `02-schemas.md` › Scenario 5, and the response is the same `meta`
`findPage` returns. The controller passes the scope from the profile and the
query whole, and what comes back already is the response. The use-case maps
each param to its column and calls `findPage`
(`04-use-cases.md` › *Lists*). Between the URL and the database nobody reshapes
a value, and between `findPage` and the client nobody rebuilds the `meta`.

**Scenario 7 — an action that reads its radius first:** `[CTL-9, CTL-7, CTL-4, CTL-14, ENT-9, ARC-CON-11]`

```typescript
// apps/api/src/controllers/console/sales/order/order.controller.contract.ts
import { ActionImpactSchema, CanSchema } from '@turystack/fields'
import { PaginatedResponseSchema } from '@turystack/query-dsl'

export const orderResponse = orderSchema
  .pick({ order_id: true, status: true, total: true })
  .extend({ can: CanSchema(['cancel', 'delete']) })

export const listOrdersSchemaResponse = PaginatedResponseSchema(orderResponse)

export const orderImpactQuery = z.object({
  action: z.enum(['cancel', 'delete']),
})

export const orderRoutes = [
  defineRoute({
    audience: 'console',
    method: 'GET',
    mocks: {
      default: { action: 'cancel', reversible: true, notice: null,
        impacted: [{ kind: 'shipment', count: 3, sample: [{ id: 'shp_1', label: 'SP → RJ' }] }],
        blocking: [] },
      notice: { action: 'cancel', reversible: true, notice: 'Os itens voltam ao estoque.', impacted: [], blocking: [] },
      blocked: { action: 'cancel', reversible: true, notice: null, impacted: [],
        blocking: [{ code: 'billing.open_invoice', count: 1 }] },
      irreversible: { action: 'cancel', reversible: false, notice: null, impacted: [], blocking: [] },
    },
    path: 'orders/{order_id}/impact',
    query: orderImpactQuery,
    response: ActionImpactSchema(),
    summary: 'Get Order Impact',
    tag: 'Order',
  }),
  defineRoute({
    audience: 'console',
    can: 'guarded',
    exceptions: [salesExceptions.orderAlreadyShipped],
    impact: 'read',
    kind: 'action',
    method: 'POST',
    mocks: { denied: salesExceptions.orderAlreadyShipped },
    path: 'orders/{order_id}:cancel',
    summary: 'Cancel Order',
    tag: 'Order',
  }),
  defineRoute({
    audience: 'console',
    can: 'guarded',
    impact: 'read',
    kind: 'action',
    method: 'DELETE',
    path: 'orders/{order_id}',
    summary: 'Delete Order',
    tag: 'Order',
  }),
]
```

`?action=delete` from a role holding `console:order.cancel` and
`console:order.read` but not `console:order.delete` is a `403`;
`?action=ship` is a `400`, the enum's answer, before any permission is read.

The cancel route writes neither its `default` (it answers nothing) nor the
access guard's 403: its `kind` derives what the schema and the declared
exceptions already say, and only the refusal the screen shows as `denied` is
written, as the catalogue class it answers with (`ARC-CTR-14`).

The verdict rides on the read, and the list pages the same response, so every
row carries `can` too — the row's menu leaves cancel out once the order has
shipped, without another call (`ENT-9`, `ARC-ERR-9`). `action` holds one value per action of the item
that reads its radius; the cancel route states both decisions, never leaving
one out (`ENT-9`, `CTL-9`). In the controller the read is a `GET`, so it comes
before the actions (`CTL-5`), under the permission of the action it previews,
never `order:read` — one key per verb, picked by the query (`CTL-9`, `CTL-14`):

```typescript
// apps/api/src/controllers/console/sales/order/order.controller.ts
@Route({
  method: 'GET',
  path: ':order_id/impact',
  summary: 'Get Order Impact',
  description: 'Reads what an action on the order reaches.',
})
@ACL({
  byQuery: 'action',
  keys: {
    cancel: PERMISSION.console.order.cancel,
    delete: PERMISSION.console.order.delete,
  },
})
async impact(
  @AuthenticatedProfile() profile: AccessProfile,
  @Request(getOrderImpactRequest) request: RequestInput<typeof getOrderImpactRequest>,
) {
  return this.getOrderImpactUseCase.execute({
    action: request.query.action,
    order_id: request.pathParameters.order_id,
    organization_id: profile.organization_id,
  })
}

@Route({ method: 'POST', path: ':order_id::cancel', summary: 'Cancel Order', description: 'Cancels an order.' })
@ACL(PERMISSION.console.order.cancel)
async cancel(/* … */) {}

@Route({ method: 'DELETE', path: ':order_id', summary: 'Delete Order', description: 'Deletes an order.' })
@ACL(PERMISSION.console.order.delete)
async delete(/* … */) {}
```

**Scenario 8 — status tabs with their counts, in one read:** `[CTL-13, CTL-5, CTL-4, ARC-CTR-8, ARC-SEC-1, SCH-L3]`

```typescript
// apps/api/src/controllers/console/sales/order/order.controller.contract.ts
import { CountsResponseSchema } from '@turystack/fields'
import { QuerySchema } from '@turystack/query-dsl'

import { orderStatusSchema } from '@acme/sales'

export const orderCountFieldSchema = z.enum(['status']).meta({ description: 'Field to count by', example: 'status', id: 'OrderCountField' })

export const countOrdersQuerySchema = QuerySchema({
  ...orderFilterShape,
  by: orderCountFieldSchema,
})

export const orderCountsResponse = CountsResponseSchema('status', orderStatusSchema).meta({ id: 'OrderCounts' })
```

`orderFilterShape` is the list's filters, search and tz (`02-schemas.md` ›
Scenario 5) — one declaration for both reads, with no sort and no pagination
here. The response is `{ field: 'status', total, by }`, every status a required
key, zero included. In the controller the counts read is a `GET` on the
collection, before the item `GET` (`CTL-5`), under the list's permission —
the counts label the list. The use-case is in the order's context, with the
list's `COLUMN` map and the list's scope in `where`, never in a filter
(`ARC-SEC-1`); `countBy` leaves out the filter on the `by` column itself:

```typescript
// apps/api/src/controllers/console/sales/order/order.controller.ts
@Route({ method: 'GET', path: 'counts', summary: 'Count Orders', description: 'Counts orders by a field.' })
@ACL('order:read')
async counts(
  @AuthenticatedProfile() profile: AccessProfile,
  @Request(countOrdersRequest) request: RequestInput<typeof countOrdersRequest>,
) {
  return this.countOrdersUseCase.execute({ organization_id: profile.organization_id, query: request.query })
}
```

```typescript
// domains/sales/src/use-cases/order/count-orders/count-orders.ts
async execute(input: CountOrdersInput) {
  const { query } = input
  const counts = await this.orderRepository.countBy({
    where: { organization_id: input.organization_id },
    by: COLUMN[query.by],
    filter: {
      status: query.status,
      total_cents: query.amount,
      created_at: query.created_at,
    },
    search: query.search && { ...query.search, fields: query.search.fields.map((field) => COLUMN[field]) },
    timeZone: query.tz,
  })

  return { field: query.by, ...counts }
}
```

The answer reads `{ field: 'status', total: 42, by: { pending: 30, paid: 10,
cancelled: 2 } }`. `?by=status&created_at=>=now-30d` answers the badge of every tab at once, and
each badge is the `meta.total_items` that tab's list returns.

## Transport contracts

- The entity's schema, in its domain, is canonical. Requests derive from
  it with `pick`/`extend`, without redeclaring fields, and a response is composed
  with `pick`, never `omit` (`ARC-CTR-10`): a field goes out because someone
  chose it.
- A derived DTO keeps the schema's field names, so the JSON on the wire is
  `snake_case` — the same spelling as the column, the schema key and the entity
  property (`SCH-3`). A request or a response is not a place to re-case a name:
  a projection that renames is a second contract, and the pick no longer proves
  which fields crossed.
- Requests and responses live in the route contract beside the controller
  because the mock, the proof and the API read the same declaration; the
  controller imports them and declares no shape.
- Each audience declares its own (`CTL-16`). The backoffice's
  `password.controller.contract.ts` writes its own `changePasswordBody`, picked
  from the domain, even though the console's says the same: an import of the
  console's contract ties one surface's document to another's, so a change one
  audience needs reaches the other unasked. Same-audience files may share a
  declaration; another audience's folder is never a source.
- A route the controller serves is a route the contract declares
  (`gate:contract-drift`). A route the Design did not validate goes back to it.
- The response represents an entity or an explicit public schema; it never leaks
  a database row, a secret or an internal field.
- Route params, query and body are validated before the use-case.
- An incompatible contract change requires a new version or a transition strategy;
  silently renaming a field is not allowed. After the Design froze it, any change
  to the contract goes back to the person (`turystack-harness` › `HRN-39`).

- The published document is **OpenAPI 3.1** — `contractDocument` and the
  document `Server.create` serves both declare `openapi: '3.1.0'`, its
  schemas JSON Schema 2020-12 as `z.toJSONSchema` writes them. A nullable
  field lists `null` among its types (`{ type: ['string', 'null'] }`, a
  nullable enum `null` among its values); a nullable `$ref` or union — and
  a nullable array item, which a generator types only from the `anyOf` — is an
  `anyOf` with a `{ type: 'null' }` branch; an exclusive bound is a number.
  3.0's `nullable: true` is never written, and a 3.0 validator refuses the
  document — validate and generate with a 3.1 reader (react-query-sdk, native-molda and
  `@turystack/openapi-sdk` read the type list and the `null` branch).
  `isNullableSchema(schema)` of `@turystack/nestjs-server` answers whether a
  published schema accepts `null`, in any of those spellings.

The concrete request/response helpers and the OpenAPI generation belong to the
`@turystack/nestjs-server` documentation.

### ❌ Never do

```typescript
// ❌ (OpenAPI 3.1 — see Transport contracts) a 3.0 spelling written into the document, or the document checked by a 3.0 validator
{ type: 'string', nullable: true }                                 // ✅ { type: ['string', 'null'] }

// ❌ [PRJ-6, CTL-L2] a request in a schemas file of its own — the mock and the
// proof never see it; it belongs to the route contract, order.controller.contract.ts
// apps/api/src/controllers/console/sales/order/order.schemas.ts

// ❌ [CTL-L3] the entity's column redeclared in the contract — the entity's own
// limits drift from the body's; organizationSchema.pick({ name: true }) carries them
export const createOrganizationBody = z.object({ name: RequiredStringSchema({ max: 120 }) })

// ❌ [CTL-11] a shape declared inside the controller — import it from the route contract beside it
const cancelOrderBody = z.object({ reason: z.string() })

// ❌ [CTL-10, TST-9] three files per resource in a flat folder, or the e2e beside the controller
// controllers/console/iam/session.controller.ts
// controllers/console/iam/session.controller.test.ts
// controllers/console/iam/session/session.controller.e2e.test.ts
// use controllers/console/iam/session/session.controller.ts + apps/api/e2e/console/iam/session.e2e.test.ts

// ❌ [CTL-10, CTL-7, CTL-15] a weak entity served under its short name, as a singleton
// apps/api/src/controllers/console/shipping/label-sequence/label-sequence.controller.contract.ts
export const labelSequenceConsoleRoutes = [
  defineRoute({ method: 'GET', operationId: 'getLabelSequence', path: 'label-sequence', … }),
]
// use controllers/console/shipping/shipping-label-sequence/shipping-label-sequence.controller.contract.ts:
// shippingLabelSequenceConsoleRoutes, GET shipping-label-sequences/{shipping_label_sequence_id}, getShippingLabelSequence
// (turystack-modeling-pattern › TAB-19; 01-project-structure.md › A weak entity, end to end)

// ❌ [CTL-12] a contract per resource shared by the audiences, away from the controllers
// apps/api/src/contracts/iam/security.contract.ts   ← password, verification and session live here
// use controllers/console/iam/password/password.controller.contract.ts, …/verification/verification.controller.contract.ts

// ❌ [CTL-17] an outcome each endpoint spells its own way — the client special-cases every one
export const signInResponse = z.object({ redirect_to: z.string() })        // nextActionResponseSchema of @turystack/nestjs-oauth/contract
export const requestCodeResponse = z.object({ sent: z.boolean() })         // CodeDispatchSchema()
defineRoute({ method: 'POST', path: 'exports', status: 202, response: z.object({}), … })  // AsyncOperationSchema()
return { ...order, message: 'Saved, but the stock is low' }                // warnings: [{ code: 'order.low_stock' }]

// ❌ [CTL-17] a union of every step, a null step, an empty pending list, an unnamed step
next_action: NextActionSchema([RedirectNextActionSchema(), ExternalLinkNextActionSchema(), ChallengeNextActionSchema()], { id: 'AnyNextAction' })  // only the steps this route reaches
next_action: RedirectNextActionSchema().nullable()                       // .optional(): absent when the flow ends
return { ...store, required_actions: [] }                                // leave the key out when nothing is pending
NextActionSchema([z.object({ type: z.literal('inspection_required') })])  // NextActionVariantSchema(…, { id: 'ShipmentInspectionRequiredNextAction' })

// ❌ [CTL-19] the resource wrapped in an envelope of entities
export const createdStoreResponse = z.object({ store: storeItem, location: storeLocationSchema.pick({ … }) })
// use storeItem.extend({ location: storeLocationSchema.pick({ … }) }) — { ...store, location }

// ❌ [CTL-20] the guard's refusals listed by hand, or a public route left to its audience's
defineRoute({ audience: 'console', exceptions: [AccessForbiddenException], … })              // defineContract({ access: AUDIENCE_ACCESS }) derives it
defineRoute({ audience: 'console', path: 'session:sign-out', … })                             // @Public() → access: 'public'

// ❌ [CTL-18] each route deciding on its own whether a half-set-up account may use it
if (!profile.organization_id) throw new ForbiddenError('Finish setup first')   // requiredActionsResolver + RequiredActionError

// ❌ [CTL-16] one audience reading another's contract — the backoffice declares its own, even if identical
// apps/api/src/controllers/backoffice/iam/password/password.controller.contract.ts
import { changePasswordBody } from '@/controllers/console/iam/password/password.controller.contract.js'

// ❌ [ARC-DEL-1] injecting a table's repository/DatabaseService/adapter into the controller
constructor(@InjectRepository('order') private readonly orderRepository: Repository<'order'>) {}

// ❌ [ARC-DEL-1] business rule / transaction in the controller
async create(@Request(s) request) {
  if (await this.orderRepository.exists({ where: (fields, { eq }) => eq(fields.code, request.body.code) })) throw new ConflictException(...)
}

// ❌ [ARC-DEL-1, ARC-CTR-8] rebuilding the page — the meta findPage returned already is the contract
const page = await this.listOrdersUseCase.execute(input)
return { items: page.data, total: page.meta.total_items }

// ❌ [CTL-6] summary with a scope qualifier
description: 'Lists invites of the organization for operators.'  // use 'Lists invites.'

// ❌ [CTL-15] no operationId, or one read off the path or the HTTP method — the hook says where, not what
defineRoute({ method: 'POST', path: 'invitations/{invitation_id}:revoke', … })   // published as post_console_invitations_invitation_id_revoke
defineRoute({ operationId: 'revoke', … })                                        // useRevoke — revoke what?
defineRoute({ operationId: 'deleteMember', method: 'DELETE', path: 'members/{membership_id}', … })  // calls RemoveMemberOrchestrator: 'removeMember'

// ❌ [ARC-CTR-15] Design state written in a route contract — the store is the runtime's
function stored(store: ContractRows) { store.members ??= acmeMembers(); return store.members }
mocks: { default: ({ store, pathParameters }) => { store.members = stored(store).filter(…) } }

// ❌ [CTL-7] action as a path segment — a segment is a resource, never a verb
@Route({ method: 'POST', path: ':invoice_id/pay', ... })      // use ':invoice_id::pay'

// ❌ [CTL-7] custom method outside POST — the decorator throws at boot
@Route({ method: 'GET', path: ':invoice_id::pay', ... })

// ❌ [CTL-7] business action disguised as CRUD instead of a custom method
@Route({ method: 'PATCH', path: ':order_id', ... })           // body { status: 'canceled' } → use ':order_id::cancel'

// ❌ [ARC-SEC-1] in a client API, trusting the scope coming from the client (forgeable)
async list(@Request(listOrdersRequest) request: RequestInput<typeof listOrdersRequest>) {
  return this.listOrdersUseCase.execute({ user_id: request.query.user_id }) // user_id came from the client!
}

// ❌ [ARC-SEC-1] accepting organization_id/user_id in the DTO of a client API
body: orderSchema.pick({ items: true, organization_id: true })

// ❌ [CTL-8] no availability endpoint, so the consumer reconstructs the rule from a listing —
// the constraint now has two implementations, and the copy is the one that diverges
// consumer: useListProducts({ name }) → data.length > 0

// ❌ [CTL-8] taken answered as an HTTP error — the consumer cannot tell it from a dead network
async availability(@Request(s) request) {
  const productAvailability = await this.getProductAvailabilityUseCase.execute(request.query)

  if (!productAvailability.available) {
    throw new productExceptions.nameAlreadyExists({ name: request.query.value })
  }
}

// ❌ [CTL-7, CTL-8] verb in the path — availability is a noun, a sub-resource of the collection
@Route({ method: 'GET', path: 'check-name', ... })          // use path: 'availability'
@Route({ method: 'POST', path: '::check-name', ... })       // custom methods are for actions

// ❌ [CTL-8] one endpoint per unique field — the rule is one concept, the enum carries the field
@Route({ method: 'GET', path: 'name-availability', ... })
@Route({ method: 'GET', path: 'sku-availability', ... })

// ❌ [CTL-8] availability gated by the resource's read permission — it guards a write
@ACL('product:read')                                        // use 'product:create' / 'product:update'

// ❌ [CTL-9] an action route with no decision — defineRoute refuses it at load
defineRoute({ method: 'DELETE', path: 'orders/{order_id}', can: 'guarded', … })

// ❌ [CTL-9, CTL-7] the impact read as a verb, or one route per action
@Route({ method: 'GET', path: ':order_id/cancel-impact', ... })    // use ':order_id/impact' + ?action=cancel
@Route({ method: 'POST', path: ':order_id::preview-cancel', ... }) // reading is not an action

// ❌ [CTL-9] impact: 'read' and no ?action= value for the verb — the confirmation has nothing to ask
query: z.object({ action: z.enum(['delete']) })                    // the cancel route declared 'read'

// ❌ [CTL-9, ARC-CON-11] the consumer counts the radius from what it loaded
// consumer: orders.data.filter((order) => order.customer_id === id).length

// ❌ [CTL-9, CTL-14] the impact read gated by the resource's read permission — it previews a write
@ACL('order:read')                                                 // use the action's key, or the byQuery map

// ❌ [CTL-14] an impact read serving several actions under one of their keys — holding cancel previews the delete
@ACL('console:order.cancel')                                       // on ':order_id/impact' with action: z.enum(['cancel', 'delete'])
// ✅ @ACL({ byQuery: 'action', keys: { cancel: PERMISSION.console.order.cancel, delete: PERMISSION.console.order.delete } })

// ❌ [CTL-14] a map whose verb carries another route's key, or names no action route — a dead verb
@ACL({ byQuery: 'action', keys: { delete: PERMISSION.console.order.update, archive: PERMISSION.console.order.archive } }) // no ':order_id::archive'

// ❌ [CTL-14] an action gated by the edit's permission — a role that edits now also cancels
@ACL('order:update')                                               // on ':order_id::cancel' — use 'order:cancel'

// ❌ [CTL-13] the consumer counts the rows it loaded — one page, not the set
// consumer: orders.data.filter((order) => order.status === 'pending').length

// ❌ [CTL-13] one list call per tab to read its total — N requests, N chances to disagree
// consumer: statuses.map((status) => useListOrders({ status, pagination: { limit: 1 } })) → meta.total_items

// ❌ [CTL-13, ARC-SEC-1] a counts read wider than its list — another permission, or a scope the list does not apply
@ACL('report:read')                                                // use the list's 'order:read'

// ❌ [CTL-13, CTL-7] one route per sliced field, or the read as a verb
@Route({ method: 'GET', path: 'status-counts', ... })              // use path: 'counts' + ?by=status
@Route({ method: 'POST', path: '::count', ... })                   // nothing is written

// ❌ [CTL-13] a missing key for a zero — the consumer has to guess it means none
by: z.record(z.string(), z.number())                               // use CountsResponseSchema('status', orderStatusSchema)

// ❌ [CTL-13, SRC-5] counts per brand over a free-text match from the relational list — that is a search's facets
countBy({ by: 'brand', search: { term: query.q, mode: 'contains', fields: ['name', 'description'] } })

// ❌ [CTL-8] availability with no self-exclusion — the edit form collides with its own record
query: z.object({ field: productUniqueFieldSchema, value: z.string() })

// ❌ [CTL-8] hand-written reason — it drifts from the message the write throws
reason: { code: 'name_taken', message: 'This name is already in use.' }

// ❌ [SCH-L3, REP-L1] pagination hand-rolled in the query schema — and under a name
// the rest of the stack does not use, so the SDK, the codec and the response meta
// each carry a different one
page: z.coerce.number().int().min(1).default(1)
pageSize: z.coerce.number().int().min(1).max(50).default(20)
// use QuerySchema({ pagination: PaginationSchema({ maxLimit: 50 }) }) from '@turystack/query-dsl'

// ❌ [ARC-SEC-1, ARC-CTR-8] scope read from the query on a client surface — the client picks it
return this.listOrdersUseCase.execute({ organization_id: request.query.organization_id, query: request.query })
```

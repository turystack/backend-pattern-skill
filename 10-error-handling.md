# Error Handling

**Concept.** A business error is typed and mapped to a stable API status/code; never a loose string, never a leaking stack. Each domain keeps one catalogue of its codes, under its own name, so a code always says which domain it belongs to.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack · Drizzle · Zod. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-backend-pattern` › *How
> a section is written*. Almost every rule here is constitutional and cited as
> `ARC-ERR-n`: what an error catalogue owes its consumers does not change when
> the framework does. Only `ERR-L1` and `ERR-L2` are local — **stack lints**,
> existing because of what `@turystack/exceptions` provides, and enforced here
> all the same.

---

**Rules defined here:** `ERR-L1` · `ERR-L2` — the law is the *Invariants* table below;
every ❌ item cites the id it violates.

## 🌐 Generic pattern (portable — stack-independent)

**The layer that throws each category is fixed** — this is `ARC-ERR-4` at the
granularity of the backend's HTTP statuses:

- **invalid input (400)** → edge/route (schema validation).
- **not found (404)** → use-case (FK/PK existence and ownership check). A
  record that belongs to another organization answers `404 <domain>.not_found`,
  the same body a missing one gets — a `403` there would confirm the id exists
  (an existence oracle).
- **business conflict (409)** → entity guard.
- **not authenticated (401) / no permission (403)** → IAM layer: `403` is the
  same organization without the permission, never another organization's record.
  Both reach the contract by themselves (`03-controllers.md` › `CTL-20`).

> The order is not arbitrary: you cannot evaluate a business guard on a record whose existence you have not proven. The category→concrete class mapping is project-specific.

**A refusal that passes with time says when.** A `429` — too many attempts, a code asked for again too soon — is the one refusal the same request will stop meeting on its own. It carries the wait: `retry_after` (whole seconds) and `retry_at` (the instant) in the body, and the `Retry-After` header for any HTTP client that already knows it. Without it the client either hammers the API or tells the person "try again later" with no later; with it, the screen says "try again in 40 s" and the button wakes up by itself. **[ERR-L2]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| ERR-L1 | Catalogue keys in `snake_case` — an exception-code namespace of its own, decided here and unaffected by how the model spells a field; `not_found` is provided per module by the library and never hand-declared in the key array | stack lint | `grit:no-blind-error-cast` | Scenario 1 / ❌ |
| ERR-L2 | A `429` carries its wait: `retry_after` (whole seconds) and `retry_at` in the body, built with `retryAfter()` of `@turystack/exceptions`, and the `Retry-After` header the transform writes from it — on `RateLimitExceededError`, on a `TooManyRequestsError` and on every catalogue code of a `tooManyRequests` group | stack lint | `gate:retry-after` | ERR-L2 / ❌ |

**Where the old local ids went.** `ERR-1`, `ERR-3` and `ERR-4` restated laws the
constitution already owned, which meant one law with two ids and a gate that
could bind to either. They map as `ERR-1`→`ARC-ERR-1`, `ERR-3`→`ARC-ERR-3`,
`ERR-4`→`ARC-ERR-4`. What was genuinely local — the key convention and the
library-provided `not_found` — survives as the stack lint `ERR-L1` (it was
`ERR-2`).

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-ERR-1` | A domain owns its codes and publishes them, under its own name. | `domains/<name>/src/support/<name>.exceptions.ts`, exported by that domain's barrel |
| `ARC-ERR-2` | The code is the contract; the message is human. | the client branches on `code`, never on the message |
| `ARC-ERR-3` | Thrown with a category class and a catalogue key, never a literal. | `throw new orderExceptions.notFound({ resource_id: input.order_id })` |
| `ARC-ERR-4` | The category decides the layer. | the four-line map above |
| `ARC-ERR-5` | Internal detail never reaches the client. | the filter serializes code + message + `metadata`; no stack, no SQL; detail only an operator needs is a plain field of the error, logged |
| `ARC-ERR-6` | The consumer branches on the code, never on the message. | the published catalogue is what the frontend imports |
| `ARC-ERR-7` | Every error becomes feedback or a propagated failure. | no empty `catch`, no catch that only logs |
| `ARC-RES-9` | No code handles a failure of our own infrastructure. | a `catch` names a business refusal (`instanceof`, `violatesUnique`) and rethrows the rest; an outage of Postgres, Redis or SQS is never a case |
| `ARC-ERR-8` | A remote read has five outcomes; all of them decided. | applies when this backend consumes a third-party API |

`ARC-ERR-8` applies whenever this backend is a **consumer**: a call to a
third-party API, an adapter, an integration. An empty list is not a failure, a
paginated response is not the complete set, and a timeout is not "no results".
Treating the five as two is the same bug the frontend makes, under another name.


---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack · Drizzle · Zod)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into the code**: the standard is zero comments (see Code Quality).

**Mechanisms per rule (NestJS):**

- **ARC-ERR-1** — `domains/<name>/src/support/<name>.exceptions.ts` with `createExceptions` from `@turystack/exceptions`, its module named after the domain, exported by that domain's barrel as `<name>Exceptions`. The same file declares `export type <Name>ExceptionCode = InferCreateExceptions<typeof <name>Exceptions>` — the union of every code the domain's catalogue can return; the framework adds `validation.invalid_payload`, `access.unauthorized`/`access.forbidden` and the category codes on top. `InferCreateExceptions` reads one module; `InferExceptionCodes` reads a record of modules, and over one module it yields `never`. There is no translation dictionary: the error body comes out of the global `AppErrorTransform` of `Server.create` as `{ status_code, code, message, ...metadata }` (snake_case like the whole wire; `AppError.statusCode` is the TS property it reads), with `code` = the stable catalogue code (`order.already_paid`) and `message` = a human sentence derived from it (`Already paid`) — the client translates by code, if it wants to. Every body carries a `code`: a catalogue code; `validation.invalid_payload` for a Zod failure on the route (with `errors[]`); `access.unauthorized` / `access.forbidden` from the access guards; a library's own code, prefixed by its module (`oauth.invalid_grant`, `database.cursor_expired`, `rate_limit.exceeded`); or, for a category class thrown on its own (`new ConflictError('...')`) and a bare Nest `HttpException`, the category code (`CONFLICT`, `NOT_FOUND`). In OpenAPI, every error response references the model named **`Exception`** in `components.schemas` (registered by `Server.create`) — the generated SDK gets a single `Exception` type.
- **ERR-L2** — `throw new otpExceptions.resendTooSoon(retryAfter(dispatch.resend_available_at))`: `retryAfter(wait)` takes seconds or a `Date` and returns `{ retry_after, retry_at }`, the metadata every `429` spreads into its body; `AppErrorTransform` of `@turystack/nestjs-server` writes `Retry-After` from `retry_after` (the CORS of `Server.create` already exposes it). `RateLimitService.consume` of `@turystack/nestjs-rate-limit` computes the window left and throws `RateLimitExceededError` with it, so `@RateLimit` needs nothing. `gate:retry-after` refuses a `new TooManyRequestsError(…)` and a throw of a `tooManyRequests` catalogue code whose arguments hold no `retryAfter(`.
- **ERR-L1** — `e.module('order', { conflict: ['already_paid'] })` — `createExceptions` injects `notFound` (code `order.not_found`) into every module; it never shows up in the groups. It refuses, when the module is built, a prefix or a code that is not snake_case (`billingBuyer`, `billing-buyer`, `AlreadyShipped`): a kebab-case domain's prefix is its name with `_` for `-` (`order_item`), and that is also its web namespace.
- **ARC-ERR-3** — the builder generates **one class per code**, grouped by **HTTP semantics** (`conflict`, `unprocessableEntity`…): `throw new orderExceptions.alreadyPaid({ order_id: order.order_id })`. Each instance carries the stable catalogue `code` (`order.already_paid`), its category's `statusCode` and `instanceof` (`ConflictError`), a human `message` derived from the code (`Already paid`) and `metadata` — never `throw new Error('string')` nor a loose message.
- **ARC-ERR-5** — `metadata` is the body: it carries only what the caller can act on — the ids of its own resource, `errors[]` of a validation. A table, a lock or idempotency key, a circuit or HTTP client name, a template id, a bucket path, a host, an engine's reason is a plain `readonly` field of the error class (`readonly table: string`), set after `super(message, undefined, code)`, and `message` is a fixed sentence with nothing interpolated. `AppErrorTransform` writes one line per `AppError` with `code`, `status_code`, `name`, `message`, `request_id`, the error's plain fields keyed snake_case (`targetId` → `target_id`; log keys are snake_case like the body — roadmap 08) and the `metadata` whole under its own `metadata` key — the line says what the body answered (`iam.already_registered` logs its `email`); a `cause` goes as its fixed code or the cause error's name. The level: `error` with the stack from 500 up, unless the library already logged the failure and flagged it with `markLogged` from `@turystack/exceptions` (`nestjs-http`, `nestjs-notifications`: then no second line); `warn` without stack below 500; `debug` for `access.unauthorized` (`DEBUG_LOGGED_CODES`). The line goes through the redact of `@turystack/nestjs-logger` (secret keys such as `password` and `token` masked at any depth, `metadata` included; contact fields such as `email` and `phone` stay readable), so a plain field reaches the log and never the body. Through `Server.create`, an `AppError` below 500 with neither plain fields nor `metadata` has no line of its own: the access line already says its `code`. A key the error is about (a rate-limit, lock, idempotency, storage or DynamoDB key; a record id the caller sent) is kept in full as a plain field, never digested or truncated (logged `key`, `target_id`) — `RateLimitExceededError.key` (with `limiter`), `LockError.key`, `IdempotencyKeyReusedError.key`, `IdempotencyInFlightError.key`, `IdempotencyResultUnavailableError.key`, `StorageObjectNotFoundError.key`, `StorageDownloadNotFoundError.targetId`, `DatabaseDuplicateKeyError.key` (attribute names and values); a translation key (`I18nMessageFailedError.key`) is a typed path of the app's catalogue and goes as is. `name` is the concrete class (`IamAlreadyRegisteredError` for `iam.already_registered`, `ConflictError` for a bare category), never `Error`. The libraries follow it: `ResilienceCircuitOpenError.circuit`, `HttpStatusError.client`.
- **ARC-ERR-4** — 400 → Zod on the route; 404 → use-case, which passes the domain's class to the read: `this.orderRepository.findByIdOrThrow(id, () => new orderExceptions.notFound({ resource_id: id }))` — the library's own `RecordNotFoundError`/`RecordNotCreatedError` (codes `record_not_found`/`record_not_created`, from `updateById` on a missing row and an `insert` that returned nothing) carry no category, so the domain's code is the one a client sees; a forged `findPage` cursor is a `BadRequestError` with code `database.invalid_cursor` (`database.cursor_expired` when its row is gone); 409 → entity guard; 401/403 → `AccessUnauthorizedException`/`AccessForbiddenException` from `@turystack/nestjs-access` (codes `access.unauthorized`/`access.forbidden`). Table of the groups below; ★ marks the ones on the validation ladder.

**Available groups (`createExceptions` · `@turystack/exceptions`) — the ★ ones belong to this architecture's validation ladder:**

| Status | Group (`e.module`) | Base class | Typical use |
|---|---|---|---|
| 400 | `badRequest` ★ | `BadRequestError` | malformed input — covered by Zod **on the route** |
| 401 | `unauthorized` ★ | `UnauthorizedError` | not authenticated / invalid credential |
| 403 | `forbidden` ★ | `ForbiddenError` | authenticated, no permission (ACL) — never another organization's record |
| 404 | `notFound` (automatic) ★ | `NotFoundError` | FK/PK existence or ownership check fails (use-case) — missing and another organization's answer alike |
| 405 | `methodNotAllowed` | `MethodNotAllowedError` | HTTP method not allowed on the route |
| 409 | `conflict` ★ | `ConflictError` | business invariant (entity guard) |
| 410 | `gone` | `GoneError` | resource permanently removed |
| 422 | `unprocessableEntity` | `UnprocessableEntityError` | invalid semantics (when 400 is not enough) |
| 429 | `tooManyRequests` | `TooManyRequestsError` | rate limit exceeded |
| 500 | `internalServerError` | `InternalServerError` | unexpected error (avoid throwing it explicitly) |
| 502 | `badGateway` | `BadGatewayError` | external provider answered invalid |
| 503 | `serviceUnavailable` | `ServiceUnavailableError` | dependency unavailable |
| 504 | `gatewayTimeout` | `GatewayTimeoutError` | external provider timeout |

> All of them extend `AppError` (`statusCode` + stable `code` + `metadata`); `isAppError(error)` does the narrowing. A class generated by `createExceptions` carries the **catalogue** code (`order.already_paid`); a library passes its own module-prefixed code as the third argument (`new UnauthorizedError(msg, meta, 'access.unauthorized')`); a category class thrown on its own carries the **category** code (`new ConflictError('...').code === 'CONFLICT'`) — never a domain's path (`ARC-ERR-3`). `ValidationError` (400) exists as a standalone class for use outside the catalogue.

### ✅ How to do it

**Scenario 1 — the domain's catalogue with `createExceptions`:** `[ARC-ERR-1, ERR-L1, ARC-ERR-3]`
```typescript
// domains/order/src/support/order.exceptions.ts — one catalogue per domain, under
// the domain's name; snake_case codes grouped by HTTP semantics
import {
  createExceptions,
  type InferCreateExceptions,
} from '@turystack/exceptions'

export const orderExceptions = createExceptions((builder) =>
  builder.module('order', {
    conflict: ['already_paid'],
    unprocessableEntity: ['empty_cart'],
  }),
)

// the union of every code the catalogue can return
export type OrderExceptionCode = InferCreateExceptions<typeof orderExceptions>
// 'order.not_found' | 'order.already_paid' | 'order.empty_cart'
```
```typescript
// domains/order/src/index.ts — the barrel publishes the catalogue and its codes
export type { OrderExceptionCode } from '@/support/order.exceptions.js'
export { orderExceptions } from '@/support/order.exceptions.js'
```

**Scenario 2 — throw the typed class from the catalogue:** `[ARC-ERR-3]`
```typescript
// use inside a use-case/entity — the accessor is a method name, so it reads like
// any method; the string it carries is an exception code, a namespace of its own
// with nothing to do with how the model spells a field
import { orderExceptions } from '@acme/order'

throw new orderExceptions.notFound({ resource_id: input.order_id }) // auto — code order.not_found
throw new orderExceptions.alreadyPaid({ order_id: order.order_id }) // code order.already_paid
// the client receives { status_code: 409, code: 'order.already_paid', message: 'Already paid', order_id }
// metadata is wire: snake_case, like every other key of the contract
```

**Scenario 3 — a route documenting the classes it can return:** `[ARC-ERR-1, ARC-ERR-3]`
```typescript
// on the route: declare the catalogue CLASSES — @Route derives status, code and
// OpenAPI examples from the class itself (the server only shows what the lib already generates)
@Route({
  method: 'POST',
  path: ':order_id::pay',
  summary: 'Pay Order',
  description: 'Pays an order.',
  responses: {
    200: orderSchemaResponse,
    exceptions: [orderExceptions.notFound, orderExceptions.alreadyPaid],
  },
})
```

### ❌ Never do

```typescript
// ❌ [ARC-ERR-3] loose string / generic class instead of the typed catalogue class
throw new Error('Order not found')

// ❌ [ARC-ERR-1] one app-wide catalogue holding every domain's codes — the codes
// stop belonging to the domain that raises them and no barrel publishes them
// apps/api/src/exceptions.ts → createExceptions((builder) => ({ order: …, invoice: … }))

// ❌ [ARC-ERR-1] a code under another domain's name
export const orderExceptions = createExceptions((builder) => builder.module('billing', { conflict: ['already_paid'] }))

// ❌ [ERR-L2] a 429 with no wait — the client either hammers the API or says "later" with no later
throw new otpExceptions.resendTooSoon()                       // otpExceptions.resendTooSoon(retryAfter(seconds))
throw new TooManyRequestsError('Slow down')                    // new TooManyRequestsError('Slow down', retryAfter(30))

// ❌ [ERR-L1] declaring not_found by hand (it is automatic)
order: builder.module('order', { notFound: ['not_found'], conflict: ['already_paid'] })
```

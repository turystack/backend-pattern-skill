# Security

**Concept.** Layered defense: authenticate (who it is), authorize (what they can do, over which resource), validate/sanitize every input, protect sensitive data at rest and in transit, limit abuse where it is attempted (the code a person can request, the password a person can guess). Least privilege at every point.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack · Drizzle · Zod. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-backend-pattern` › *How
> a section is written*. **This section owns no law of its own** — every rule
> here is constitutional, defined in `turystack-architecture-pattern` ›
> `07-security.md` and cited as `ARC-SEC-n`. That is not an accident: what
> makes an authorization check correct does not change when the framework
> does. What is genuinely backend-specific is the *mechanism*, and that is the
> whole 🛠️ half.

---

**Rules defined here:** none — every rule this file states is defined
elsewhere and cited by id.

## 🌐 Generic pattern (portable — stack-independent)

### Governed by the constitution

Read `07-security.md` in the constitution for the law's text. Here is the map
from each law to the backend's expression of it:

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-SEC-1` | Scope and ownership come from the authenticated context. | `@AuthenticatedProfile()`; never `@Body`/`@Query`/`@Param` for scope |
| `ARC-SEC-2` | The backend is the authorization authority. | the guard decides; whatever the client renders is presentation |
| `ARC-SEC-3` | Authorization is operation **plus** resource. | `@ACL('invite:read', …)` with the workspace declared by the route |
| `ARC-SEC-4` | Input validated at the edge; an unknown field is rejected. | Zod `.strict()` on the route schema (see `02-schemas.md`) |
| `ARC-SEC-5` | Mass assignment impossible by construction. | `.pick` on the schema; nothing outside the pick reaches the use-case |
| `ARC-SEC-6` | A secret is hashed at rest and compared timing-safely. | `hashCode`/`verifyCode`; never `===` |
| `ARC-SEC-7` | Secrets never enter a log, span, metric or response. | the response is `schema.pick({...})`, so a secret goes out only if someone picks it (`ARC-CTR-10`); no secret field in a log |
| `ARC-SEC-8` | A third-party request has its origin verified before any effect. | webhook middleware validates the provider signature, rejects `401` |
| `ARC-SEC-9` | A sensitive operation is traceable. | the operation logs actor and time (see `13-telemetry.md`) |
| `ARC-SEC-10` | Untrusted data is neutralized at the **output** point. | bound SQL parameter, escaping per format, CSV formula prefix, log field |
| `ARC-SEC-11` | A credential has a single owner. | read through the owning service, never from storage |
| `ARC-SEC-12` | A permission id comes from the product's single catalogue. | ids born here and published through contract generation |

**Where the old local ids went.** This section used to restate seven of those
laws as `SEC-1`…`SEC-7`, with numbering that did not line up (`SEC-4` was
`ARC-SEC-3`, `SEC-7` was `ARC-SEC-4`). Anything citing the old ids maps as:
`SEC-1`→`ARC-SEC-1`, `SEC-2`→`ARC-SEC-6`, `SEC-3`→`ARC-SEC-7`,
`SEC-4`→`ARC-SEC-3`, `SEC-5`→`ARC-SEC-5`, `SEC-6`→`ARC-SEC-8`,
`SEC-7`→`ARC-SEC-4`.

`ARC-SEC-10` is not a frontend concern. The backend writes into several
interpreters: SQL (bound parameter, never concatenation), email and PDF
(escaping for the final format), CSV (formula prefix neutralized), shell (bound
argument), structured log (a field, never interpolation — `ARC-OBS-3`).
`ARC-SEC-4` validates the input; it does not know where the value goes next.

`ARC-SEC-12` puts the catalogue's owner here: permission identifiers are born on
this side and travel through contract generation (`ARC-CTR-1`). Renaming one
without publishing is a contract break, not an internal refactor.

---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack · Drizzle · Zod)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **The examples are written as the code is** (`PRJ-13`): no law id and no explaining comment inside a ✅ block — the prose around it explains. A ❌ block names the id it violates as its label.

**Mechanisms per rule (NestJS · `@turystack/nestjs-access`):**

- **ARC-SEC-1** — `@AuthenticatedProfile()` injects the `AccessProfile` resolved by the guard; the use-case receives `profile.organization_id`/`workspace_id` **from the profile**, never from `@Body`/`@Query`/`@Param`, to define ownership. After authorizing, the entity confirms the resource belongs to the scope; a record of another organization fails that check with the domain's `notFound` — `404 <domain>.not_found`, the very body a missing record gets, so no answer reveals that an id exists elsewhere. `403` stays for the same organization without the permission (`ARC-SEC-3`). On a list the scope is `findPage`'s `where`, from that same input — never a key of the query schema and never a `filter` (`ARC-CTR-8`, `REP-L1`). `profile.organization_id` is `null` while a person has chosen no organization (`turystack-modeling-pattern` › `IAM-7`): an operation of the `auth` audience scopes by `profile.user_id`, and an organization-scoped use-case types its input `string`, so a `null` never reaches a `where` — the object form reads `{ organization_id: null }` as `IS NULL`, every row no organization owns.
- **ARC-SEC-6** — `hashCode(plainCode)` (the domain's primitive in `support/crypto/`, `PRJ-11`) before persisting; `verifyCode(plain, hash)` (timing-safe) on verification; never `otp.code_hash === plain`.
- **ARC-SEC-7** — `schema.pick({...})` on the response schema, in the route contract beside the controller (`ARC-CTR-10`); the log never receives `password`/`token` fields (see `13-telemetry`). Secrets (e.g. `ACCESS_SECRET`) come from the validated env — never literals (see `01-project-structure`).
- **ARC-SEC-3** — `@ACL('invite:read')` covers the operation (401 without a token, 403 without permission — CASL); JWT tokens are issued **per workspace** (`AccessTokenService.issueTokens(userId, { workspaceId })`), and workspace grants only hold in the workspace declared on the route via `@ACL(perm, (request) => ({ workspaceId: request.params.workspace_id }))`. `@Auth()` alone covers authentication only (401); the two stack up in a fully protected controller (see `03-controllers`). Neither status is listed on the route: the contract derives both from the audiences the guards read (`CTL-20`).
- **ARC-SEC-5** — the DTO uses `.pick` on the Zod schema; whatever is not in the pick never reaches the use-case/repo (see `03-controllers`).
- **ARC-SEC-8** — the webhook middleware reads `X-Signature`/`X-Hub-Signature` and rejects with `401` before reaching the handler. A provider whose signature needs its SDK is verified by the port, in the operation that stores the notification, before the insert (`ARC-DEL-10`).
- **ARC-SEC-4** — Zod schema with `.strict()` on the route; lengths via `.max()`/`.min()`/`.regex` (see `02-schemas`).

### ✅ How to do it

**Scenario 1 — authorization by operation + scope + ownership (anti-IDOR):** `[ARC-SEC-1, ARC-SEC-3]`
The operation is the ACL's, the workspace is declared by the route, and the
ownership comes from the profile — never from the input. The use-case injects
its context's table from the library and confirms the resource belongs to the
scope: another organization's invite answers `404 invite.not_found`, the same
as a missing one — never `403`, which would confirm the id exists.

```typescript
@ACL('invite:read', (request) => ({ workspaceId: request.params.workspace_id }))
@Get('workspaces/:workspace_id/invites/:invite_id')
async getInvite(
  @Param('invite_id') inviteId: string,
  @AuthenticatedProfile() profile: AccessProfile,
) {
  return this.getInviteUseCase.execute({ invite_id: inviteId, organization_id: profile.organization_id })
}

constructor(
  @InjectRepository('invite') private readonly inviteRepository: Repository<'invite'>,
) {}

async execute(input: GetInviteInput) {
  const invite = await this.inviteRepository.findByIdOrThrow(
    input.invite_id,
    () => new inviteExceptions.notFound({ resource_id: input.invite_id }),
  )

  invite.checkIfBelongsToOrganization(input.organization_id)

  return invite
}
```

**Scenario 2 — secret hashed before persisting; timing-safe comparison:** `[ARC-SEC-6]`
The secret is hashed before it is persisted and compared timing-safely, never
with `===`; the use-case is in the `otp` context and injects
`Repository<'otp'>`:

```typescript
await this.otpRepository.insert({ ...input, code_hash: await hashCode(plainCode) })

const otp = await this.otpRepository.findByIdOrThrow(input.otp_id, notFound)
const codeMatches = await verifyCode(plainCode, otp.code_hash)
```

**Scenario 3 — a response picks what leaves, so a secret never does:** `[ARC-SEC-7, ARC-CTR-10]`
```typescript
// apps/api/src/controllers/console/iam/user/user.controller.contract.ts
export const userResponse = userSchema.pick({ user_id: true, name: true, email: true })
```

**Scenario 4 — a list scoped by `where`, filtered by the query:** `[ARC-SEC-1, ARC-CTR-8]`
A column added tomorrow stays in until someone picks it. On a list, the scope
comes from the profile and lands in `where`; the query only narrows inside it:

```typescript
return this.inviteRepository.findPage({
  where: { organization_id: input.organization_id },
  filter: { status: input.query.status },
  pagination: input.query.pagination,
})
```

### ❌ Never do

```typescript
// ❌ [ARC-SEC-6] persisting a secret (OTP/password/token) in plaintext
await this.otpRepository.insert({ code: plainCode })

// ❌ [ARC-SEC-1] scope coming from client input (IDOR)
async listOrders(@Query('organization_id') organizationId: string) {}

// ❌ [ARC-SEC-1, ARC-SEC-3] authenticating only, without operation or scope/ownership (IDOR)
@Auth() // authenticates, but without @ACL + ownership one tenant sees another's resources

// ❌ [ARC-SEC-1] another organization's record answered 403 — the status says the id exists (existence oracle)
if (invite.organization_id !== input.organization_id) { throw new AccessForbiddenException() } // use inviteExceptions.notFound

// ❌ [ARC-SEC-5] mass assignment: spreading raw input into the repo/entity
await this.userRepository.insert({ ...request.body }) // only fields via .pick in the DTO

// ❌ [ARC-SEC-1, SCP-6] a scoped read's scope as a list filter — the client chooses which organization it reads
// (only an internal across-organizations operation filters by organization)
return this.inviteRepository.findPage({
  filter: { organization_id: input.query.organization_id },
  pagination: input.query.pagination,
})

// ❌ [ARC-SEC-7] leaking a secret in the response or in the log
return user // contains password
this.logger.info('signIn', { email, password })

// ❌ [ARC-SEC-6] comparing a secret with === (timing attack)
if (otpCode.code === plainCode) { /* ... */ }

// ❌ [ARC-SEC-8] processing a webhook without validating the provider's signature
@Post('webhook') async handleWebhook(@Body() body: unknown) { /* no verification */ }
```

### Adjacent concerns and who owns them

None of these is undecided — each already has an owner, and the reason they are
listed here is that a security review reaches for them and needs to know where
to look rather than inventing a local implementation (`ARC-LAY-8`):

| Concern | Owner | The law that applies |
|---|---|---|
| The sign-in limits: codes per purpose and target, attempts per code, the password lockout | the IAM domain — entities and use-cases (*Limits*, below) | `ARC-SEC-3` — abuse is an authorization outcome, answered with the domain's catalogue code |
| Rate limiting of another public surface | raw volume at the edge — the reverse proxy's `limit_req`, an API Gateway throttle, a WAF rule; a business limit as a rule of the domain over its own rows (*Limits*). `@RateLimit` or `RateLimitService` of `@turystack/nestjs-rate-limit` when the API runs on several instances **and** the limit is per person and invisible to the edge (`ARC-CON-12`), counted on a DynamoDB table of its own (`<stage>-<project>-rate-limit`) | `ARC-SEC-3` — the generated project ships none |
| The sign-in server and its sign-ins in progress | `@turystack/nestjs-oauth`, with `PostgresqlOAuthCodeStore` on the project's database, its table from `oauthStoreTables(schema)` | `ARC-SEC-1` — the session comes from it, never from the client |
| Sign-in with a provider | `@turystack/nestjs-social-auth` resolves the provider's identity; the account is the domain's | `ARC-SEC-1` |
| TLS, security headers, CORS | `@turystack/nestjs-server` configuration | `ARC-TOP-3` — declared by the app that terminates the request, not per route |
| Secret storage and rotation | `@turystack/nestjs-config` + the deployment | `ARC-SEC-11` — one owner per credential; rotation never means a second copy |
| Output sanitization per interpreter | the writing adapter | `ARC-SEC-10` — neutralized at the output point, per destination |
| Encryption at rest | the database/storage layer | `ARC-SEC-6` — a secret is hashed; a reversible field is encrypted, and the key has one owner |
| Audit trail of a sensitive operation | `@turystack/nestjs-audit`: `auditTables(schema)` in the database schema, the catalogue (`defineAuditAction`, `defineAuditCatalogue`) in the audit domain, `AuditTrailModule.register` and the `AuditTrailHandler` in the workers — the handler reacting to the operation's event (`turystack-modeling-pattern` › `15-model-audit-trail.md`), never the use-case (`EVT-4`) | `ARC-SEC-9` — who ran it and when, as fields, never interpolated |
| Erasure and retention of what is stored here | the domain that owns the record | `ARC-DAT-1`, `ARC-DAT-3` |

What is genuinely open is **the numbers** of what is not a sign-in limit: a
surface's rate limit and the key rotation cadence are product decisions, and
they belong in the app's configuration schema (`ARC-TOP-6`) where they are
validated at boot — not in this skill, and not as literals in a guard.

### Limits

The abuse a sign-in invites is bounded where the abuse happens — in the
domain, on the rows the attempt writes — not in a request counter in front of
it. There is no `RateLimitModule`, no shared counter and no limiter guard in the
generated IAM: the limits are rules of the entities and the use-cases that
issue and check, their numbers in the entity's `.constants.ts` (`PRJ-12`), and
the refusal a catalogue code of the domain (`ARC-ERR-1`).

| What is limited | Where | The rule |
|---|---|---|
| Codes issued per purpose and target | `otp/create-otp` counts the codes of the same `purpose` for the same `target` in the window, and refuses above it with `iam.otp_limit_exceeded` | `sign_in` 5 per 15 min · `email_verification` 5 per 15 min · `phone_verification` 3 per 15 min · `password_reset` 3 per 60 min — `otp.constants.ts` |
| Attempts per code | `Otp` increments `attempts` on a wrong code and refuses the code past the ceiling | 5 attempts — `MAX_OTP_ATTEMPTS` |
| Password sign-in, per person | `User` counts `failed_sign_in_attempts`, locks with `sign_in_unlocks_at` after the threshold, and resets both on a right password | `user.constants.ts` |

The values and the columns are the model's: `turystack-modeling-pattern` ›
`IAM-6`, `turystack-modeling-pattern` › `IAM-24` and
`turystack-modeling-pattern` › `IAM-25`. A limit read from the rows the domain already
writes needs no second store: a code is a row of `otp`, so the count is a read
of `otp` in the same context. A refusal for a limit is not a verdict: `can`
never reports it (`ENT-9`).

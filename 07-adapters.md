# Adapters

**Concept.** Ports & adapters, inside the domain, for **providers outside the system** and nothing else: every external dependency no library covers (payment gateway, app-store billing, maps) sits behind a **port** — an interface and its token — that the domain needing it declares in a folder of its own, `domains/<domain>/src/ports/<name>/`. An **adapter implements a concrete external provider** obeying that port, and lives in the same domain, quarantined in `domains/<domain>/src/adapters/<name>/`; the operations depend on the port, the provider is a swappable detail, and only the domain's module binds one to the other.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> @turystack · Drizzle · Zod. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-backend-pattern` › *How
> a section is written*.

---

**Rules defined here:** `ADP-2` · `ADP-3` · `ADP-4` · `ADP-5` · `ADP-6` ·
`ADP-7` · `ADP-9` · `ADP-L1` — the law is the *Invariants* table below; every ❌ item cites the id
it violates.

**Retired ids:** `ADP-1` · `ADP-8` — retired, not renumbered. A review or commit citing
one points at a rule that no longer exists; the number is never reused.

## 🌐 Generic pattern (portable — stack-independent)

**ARC-LAY-8 — port owned by the domain, adapter quarantined beside it.**

Every external dependency no library covers sits behind a **port owned by the domain that needs it** — not by the provider, not by an app. The operations depend on the port; the adapter that fulfils it lives in that same domain, behind the port, and takes its configuration from the domain's module, which each delivery app configures. The provider is a detail swappable by configuration or injection. **[ARC-LAY-8]**

**ADP-2 — injection via token/interface; never direct instantiation.**

The adapter is never instantiated by the caller. It is **injected by DI via token/interface**. The caller declares the dependency by the contract — not by the concrete implementation. **[ADP-2]**

**ADP-3 — no business logic; no knowledge of the domain schema.**

The adapter contains **no** business rule and does not import a domain schema. Its only role is to adapt the external provider's input/output to the interface contract. **[ADP-3]**

**ADP-4 — provider client received via DI; never created inside the concrete implementation.**

The external provider's client (e.g.: S3Client, SMTPTransport) is created externally and **injected** into the concrete implementation. The concrete implementation **never** instantiates the client inside itself. **[ADP-4]**

**ADP-5 — strategy with multiple providers: selection via a map; never an inline if/switch.**

When the adapter supports multiple providers, selection goes through **`Record<Provider, IAdapter>`**; the service indexes directly by the key. A provider if/switch scattered across the code is forbidden. **[ADP-5]**

**ADP-6 — three forms of adapter; always question which one fits.**

1. **Direct adapter (1 provider)** — fixed provider; the adapter is bound straight to the port, with no service.
2. **Strategy via payload `(provider, input)`** — the caller passes the `provider` in the input; the service selects by that key.
3. **Strategy resolved internally (no provider in the payload)** — the service resolves the provider **internally** from the options the domain's module received; the caller does **not** pass the provider. A provider stored as data is read by the use-case and passed in — Form 2.

Strategies are a form of adapter and defer the resolution details here (see `07-adapters.md`). **[ADP-6]**

**ADP-7 — a port stands for a provider outside the system.**

Stripe, a map, a carrier, an app store: something this repository does not own and a test replaces. Another domain is not one. A port that asks another domain a question hides an ordinary call: the asking domain declares what the other must answer, a module binds one of its operations to the token, and nobody reading either side finds the order in which things happen. An action that needs two domains is a flow of `domains/~orchestration`, which calls both and hands the answer over as input (`ARC-LAY-4`, `04-use-cases.md` › *Flows and steps*). A file is not a provider either: it is the storage library's (`ARC-LAY-8`). So every port has an adapter in its own domain, and no `*_PORT` is ever answered by an operation. **[ADP-7]**

**ADP-9 — a port is never optional.**

A port is injected required: never `@Optional()` on its `@Inject`, never a branch on the port being `undefined` (`if (port === undefined) return []`, `port?.method()`, `?? []` after the call). An optional port lets the app boot with the binding missing, and the operation then answers as if the provider had nothing — no charge, no delivery date, a sale refused for a reason that is not the real one: the data and the action disappear in silence. A missing binding fails where it is cheapest to see, at boot, in the API and in every worker module that registers the operation. A provider chosen by configuration (`none` when the key is absent) is an adapter of its own that says so (`provider: 'none'`) and refuses what it cannot do — never `undefined`. A test binds an explicit stub for each port its module needs. **[ADP-9]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| ADP-2 | Adapter injected via token/interface; never instantiated directly by the caller | constitutional | `grit:no-adapter-new` | Forms 1–3 / ❌ |
| ADP-3 | Adapter with no business logic; does not know the domain schema | constitutional | `gate:adapter-imports` · `biome:noRestrictedImports` · `manual` | ❌ — the rule inside a method is review |
| ADP-4 | Provider client received via DI; never created inside the concrete implementation | constitutional | `grit:no-client-in-adapter` | Form 1 / ❌ |
| ADP-5 | Strategy via `Record<Provider, IAdapter>`; never an inline if/switch | constitutional | `grit:no-provider-switch` | Forms 2–3 / ❌ |
| ADP-6 | Three forms: direct / strategy-payload / strategy-internal; question which one; Strategies = a form of adapter (see 07-adapters.md) | constitutional | `manual` | Forms 1–3 |
| ADP-7 | A port stands for a provider outside the system: it has an adapter in its own domain (`adapters/{name}/`), and no `*_PORT` is bound to a use-case, an orchestrator, a flow or a step. What another domain answers is called by a flow; a file is the storage library's | constitutional | `gate:port-external` | ❌ |
| ADP-9 | A port is never optional: no `@Optional()` on the `@Inject` of a `*_PORT` token and no branch on the port being `undefined`; a missing binding fails the boot (API and workers), a provider chosen by configuration is an adapter that says `none`, and a test binds an explicit stub | constitutional | `gate:required-port` | ❌ |
| ADP-L1 | Structure: the port in its own folder `domains/{domain}/src/ports/{name}/` (`{name}.port.ts`: interface + `Symbol`; `{name}.types.ts`; no `index.ts`), the adapter in `domains/{domain}/src/adapters/{name}/` of the same domain: `{name}.module.ts` (client bootstrap, receives the domain's options), `{name}.service.ts` when it is a strategy, `{name}.types.ts`, `{name}.constants.ts` when the module has tokens of its own (its options, a provider client), `{provider}/{provider}.adapter.ts` — never in an app or a package, and no second interface inside `adapters/` | stack lint | `gate:adapter-structure` | The tree |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows in this section is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-LAY-8` | Lib used directly; integration without a lib behind a port of the domain, its adapter in that domain. | a `@turystack/*` service is injected as-is; only an unowned integration gets a port (interface + `Symbol`) in `src/ports/{name}/` and an adapter in `src/adapters/{name}/` |
| `ARC-LAY-2` | Domain declares what it needs, not who does it; the infrastructure is quarantined behind the port. | a use-case depends on the port's `Symbol` and never imports from `adapters/`; the domain's module binds the adapter to the port; the app passes only configuration |


---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack · Drizzle · Zod)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **The examples carry no law id** (`PRJ-13`); a ❌ block names the id it violates as its label.

**Library × adapter boundary (decide BEFORE creating any adapter).** Infra that a `@turystack` lib covers — cache (`nestjs-cache`), lock (`nestjs-lock`), rate-limit (`nestjs-rate-limit`), idempotency (`nestjs-idempotency`), storage (`nestjs-storage`), notifications — in-app, e-mail, WhatsApp, push, realtime (`nestjs-notifications`), tokens/access (`nestjs-access`), the OAuth server (`nestjs-oauth`), social-auth (`nestjs-social-auth`), events (`nestjs-events`), database (`nestjs-database`), logs (`nestjs-logger`) — the whole list is the catalogue's (`turystack-harness` › `HRN-53`) — **never becomes an adapter**: register the lib's module **once at the root** and inject its service. The lib **already is** the port (ARC-LAY-8), with the provider as a detail swappable by configuration. Notifying is the plainest case: the use-case sends its domain's topic with `notificationService.send` (the topic imports its templates, beside it in the domain's `notifications/`, `PRJ-15`), and the `nestjs-notifications` worker on its queue renders and delivers it (`EVT-4`); the stage-or-local choice (SES with `EMAIL_FROM` — Floci's SES on a developer machine, where the test inbox reads it, AWS's on a stage; `WHATSAPP_DELIVERY`, `PUSH_DELIVERY`, `REALTIME_EVENTS_ENDPOINT`) and the test run's marks are the library's, so the domain declares no sender port and no sender adapter exists. A link the message carries reads its base URL from `ConfigService` (`AUTH_APP_URL`), not from a links port. A domain's `src/adapters/` exists **only** for an integration no lib covers — payment gateway, app-store billing, maps, postal-code lookup — and those follow the pattern below in full. `nestjs-http` does **not** move an integration to the lib side: a payment gateway called over HTTP is still an adapter; `nestjs-http` is the client that adapter receives (ADP-4), registered in the adapter's own module — never at the root.

**Mechanisms per rule (NestJS):**

- **ARC-LAY-8** — `export const PAYMENT_PORT = Symbol('PAYMENT_PORT')` + `export interface PaymentPort`, both in `domains/billing/src/ports/payment/payment.port.ts`; the use-case depends on `PaymentPort`, never on the concrete implementation. Infra covered by a `@turystack` lib: the interface is already the lib's — do not create another one on top.
- **ARC-LAY-2** — nothing in the domain imports from `adapters/` but the domain's module (`{domain}.module.ts`) and the adapter's own files. A use-case injects the port's `Symbol`; an orchestrator composes use-cases and injects no port either (`ARC-LAY-9`). An app imports from the domain package its module, its use-cases and its orchestrators — never an adapter class.
- **ADP-2** — `@Inject(PAYMENT_PORT) private readonly paymentPort: PaymentPort`; never `new StripePaymentAdapter()`.
- **ADP-3** — the concrete implementation imports nothing from the domain's entities, use-cases or orchestrators, and no other domain; it speaks the port's types (`ports/{name}/{name}.types.ts`) and its own (`adapters/{name}/{name}.types.ts`).
- **ADP-4** — client bootstrap in `{name}.module.ts`: the module's `registerAsync` receives the adapter's options from the domain's module and provides them (with any SDK client built from them via `useFactory`) under the module's own tokens in `{name}.constants.ts`; the concrete implementation receives the ready client via `@Inject`. An HTTP provider's client is bootstrapped with `HttpModule.forFeature(name, options)` in that same module and received via `@InjectHttpClient(name)`; the credential comes from the adapter's options, never from `ConfigService` or `process.env`. The client is not global, so other modules cannot reach it — but DI does not stop another module from importing `forFeature` itself, or a module that re-exports it from handing the client on: `forFeature` is imported only under a domain's `src/adapters/**` (checked in review).
- **ADP-5** — `@Inject(PAYMENT_ADAPTERS) private readonly paymentAdapters: Record<PaymentProvider, PaymentPort>` in `payment.service.ts`; access via `this.paymentAdapters[input.provider]`.
- **ADP-6** — first ask: does a `@turystack` lib cover it? → then it is not an adapter. Then: fixed provider → Form 1; caller decides → Form 2; the domain's options decide → Form 3; a provider stored as data → the use-case reads it → Form 2.
- **ADP-7** — `gate:port-external` asks every `ports/{name}/{name}.port.ts` for an adapter in `adapters/{name}/` of the same domain, and refuses a `{ provide: *_PORT }` whose object names a `*UseCase`, an `*Orchestrator`, a `*Flow` or a `*Step`, in a domain's module or an app's.
- **ADP-L1** — the paths below; `gate:adapter-structure` refuses an adapter outside a domain's `src/adapters/{name}/{provider}/`, one without `{name}.module.ts` or without `ports/{name}/{name}.port.ts`, a `*.port.ts` anywhere but `domains/{domain}/src/ports/{name}/{name}.port.ts` — a port or its `.types.ts` flat in `ports/` (`ports/{name}.port.ts`, the old layout) and a port in a folder not named for it included — an app's `src/adapters/`, a `support/ports/`, and a `*.interface.ts` inside `adapters/` (by file name: a second interface written in a `.types.ts` is review); a test's own double under `e2e/`, `testing/` or `support/test/` is not read. `gate:adapter-imports` refuses anything in a domain but its `{domain}.module.ts` and the adapter's own files importing from `adapters/` (`ARC-LAY-2`), an app reaching a domain's `adapters/`, and an adapter importing outside `ports/` and its own folder, or any domain package (`ADP-3`).

The example is billing, with one adapter of each kind. `payment` is a strategy
over Stripe, the App Store and Google Play — verify a webhook, normalise its
event, read a subscription and its transactions. `payment-gateway` is direct,
Stripe only — checkout, subscription changes, refund, connected account,
payout. The names are illustrative; the shape is the law.

```
domains/billing/src/
  billing.module.ts                    # BillingModule.registerAsync + BillingOptions: binds adapters to ports
  ports/                               # what the operations depend on — one folder per port, no index.ts
    payment/
      payment.port.ts                  # PaymentPort + PAYMENT_PORT
      payment.types.ts                 # PaymentProvider, inputs and outputs
    payment-gateway/
      payment-gateway.port.ts          # PaymentGatewayPort + PAYMENT_GATEWAY_PORT
      payment-gateway.types.ts
  adapters/                            # the infrastructure, quarantined
    payment/                           # strategy (Form 2)
      payment.module.ts                # registerAsync(options) → PAYMENT_PORT
      payment.service.ts               # implements PaymentPort over Record<PaymentProvider, PaymentPort>
      payment.types.ts                 # PaymentOptions: what each provider needs
      payment.constants.ts             # PAYMENT_OPTIONS, PAYMENT_ADAPTERS — the module's own tokens
      stripe/stripe.adapter.ts
      app-store/app-store.adapter.ts
      google-play/google-play.adapter.ts
    payment-gateway/                   # direct (Form 1)
      payment-gateway.module.ts        # registerAsync(options) → PAYMENT_GATEWAY_PORT
      payment-gateway.types.ts         # PaymentGatewayOptions
      payment-gateway.constants.ts     # PAYMENT_GATEWAY_OPTIONS
      stripe/stripe.adapter.ts
  use-cases/                           # inject the ports, never adapters/
  orchestrators/                       # compose use-cases; no port, no adapter (ARC-LAY-9)
```

### ✅ How to do it

**The port — what the use-case depends on:** `[ARC-LAY-8, ADP-L1]`
```typescript
// domains/billing/src/ports/payment/payment.port.ts
export const PAYMENT_PORT = Symbol('PAYMENT_PORT')

export interface PaymentPort {
  verifyWebhook(input: VerifyWebhookInput): Promise<boolean>
  normalizeEvent(input: NormalizeEventInput): Promise<PaymentEvent>
  getSubscription(input: GetSubscriptionInput): Promise<ProviderSubscription>
  listTransactions(input: ListTransactionsInput): Promise<ProviderTransaction[]>
}

// domains/billing/src/use-cases/payment-event/receive-payment-event/receive-payment-event.use-case.ts
@Injectable()
export class ReceivePaymentEventUseCase {
  constructor(@Inject(PAYMENT_PORT) private readonly paymentPort: PaymentPort) {}
}
```

**Form 1 — direct adapter (1 provider):** `[ARC-LAY-8, ADP-2, ADP-6, ADP-L1]`
```typescript
// domains/billing/src/adapters/payment-gateway/payment-gateway.module.ts — the one provider is the port
providers: [{ provide: PAYMENT_GATEWAY_PORT, useClass: StripePaymentGatewayAdapter }],
exports: [PAYMENT_GATEWAY_PORT],
```

**Form 2 — strategy via payload `(provider, input)`:** `[ARC-LAY-8, ADP-2, ADP-5, ADP-6]`
```typescript
// domains/billing/src/adapters/payment/payment.service.ts
@Injectable()
export class PaymentService implements PaymentPort {
  constructor(
    @Inject(PAYMENT_ADAPTERS)
    private readonly paymentAdapters: Record<PaymentProvider, PaymentPort>,
  ) {}

  verifyWebhook(input: VerifyWebhookInput) {
    return this.paymentAdapters[input.provider].verifyWebhook(input) // provider comes from the payload
  }
}

// domains/billing/src/adapters/payment/payment.module.ts — each provider, then the map, then the port
providers: [
  StripePaymentAdapter,
  AppStorePaymentAdapter,
  GooglePlayPaymentAdapter,
  {
    provide: PAYMENT_ADAPTERS,
    inject: [StripePaymentAdapter, AppStorePaymentAdapter, GooglePlayPaymentAdapter],
    useFactory: (stripe: PaymentPort, appStore: PaymentPort, googlePlay: PaymentPort) => ({
      app_store: appStore,
      google_play: googlePlay,
      stripe,
    }),
  },
  { provide: PAYMENT_PORT, useClass: PaymentService },
],
exports: [PAYMENT_PORT],
```

**Form 3 — strategy resolved internally (no provider in the payload):** `[ARC-LAY-8, ADP-2, ADP-5, ADP-6]`
```typescript
@Injectable()
export class PaymentService implements PaymentPort {
  constructor(
    @Inject(PAYMENT_ADAPTERS)
    private readonly paymentAdapters: Record<PaymentProvider, PaymentPort>,
    @Inject(PAYMENT_OPTIONS) private readonly paymentOptions: PaymentOptions,
  ) {}

  getSubscription(input: GetSubscriptionInput) {
    return this.paymentAdapters[this.paymentOptions.provider].getSubscription(input) // resolved internally, from the domain's options
  }
}
// Form 3's PaymentOptions carries `provider` beside each provider's credentials; Form 2's does not
```

> The internal rule reads the options the domain's module received — which the app filled from its typed config (`ARC-TOP-6`) — never `ConfigService`, `process.env` or a table: an adapter injects no repository. A provider stored per tenant is data — the use-case reads it and passes it, which is Form 2. **[ADP-3, UC-1]**

> Bootstrap (creating the client) lives in the adapter's `module` via `useFactory`, from the options it received; the concrete implementation receives the ready client via DI. **[ADP-4]**

**The domain's module — the app passes configuration, the domain wires the rest:** `[ARC-LAY-2, ARC-LAY-8, ADP-4]`
```typescript
// domains/billing/src/billing.module.ts
export type BillingOptions = {
  payment: PaymentOptions
  paymentGateway: PaymentGatewayOptions
}

@Module({})
export class BillingModule {
  static registerAsync(options: BillingAsyncOptions): DynamicModule {
    const optionsOf = async (...dependencies: unknown[]) => options.useFactory(...dependencies)

    return {
      exports: [PaymentModule, PaymentGatewayModule], // the port tokens, as DI exports — never as package exports
      imports: [
        PaymentModule.registerAsync({
          inject: options.inject,
          useFactory: async (...dependencies: unknown[]) => (await optionsOf(...dependencies)).payment,
        }),
        PaymentGatewayModule.registerAsync({
          inject: options.inject,
          useFactory: async (...dependencies: unknown[]) => (await optionsOf(...dependencies)).paymentGateway,
        }),
      ],
      module: BillingModule,
    }
  }
}

// apps/api/src/modules/domains/billing.module.ts — the app's closure: the configuration in, the use-cases it consumes
// registered as ever (ARC-TOP-3); apps/workers does the same from its own config.schema.ts
@Module({
  imports: [
    BillingModule.registerAsync({
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => ({
        payment: {
          stripe: { secretKey: configService.get('STRIPE_SECRET_KEY'), webhookSecret: configService.get('STRIPE_WEBHOOK_SECRET') },
          appStore: { issuerId: configService.get('APP_STORE_ISSUER_ID'), privateKey: configService.get('APP_STORE_PRIVATE_KEY') },
          googlePlay: { serviceAccount: configService.get('GOOGLE_PLAY_SERVICE_ACCOUNT') },
        },
        paymentGateway: { stripe: { secretKey: configService.get('STRIPE_SECRET_KEY') } },
      }),
    }),
  ],
  providers: [ReceivePaymentEventUseCase, RefundPaymentUseCase],
  exports: [ReceivePaymentEventUseCase, RefundPaymentUseCase],
})
export class BillingDomainModule {}
```

**HTTP provider — client bootstrapped in the adapter module:** `[ADP-4, ADP-L1]`
```typescript
// domains/billing/src/adapters/payment-gateway/payment-gateway.module.ts
@Module({})
export class PaymentGatewayModule {
  static registerAsync(options: PaymentGatewayAsyncOptions): DynamicModule {
    return {
      exports: [PAYMENT_GATEWAY_PORT],
      imports: [
        HttpModule.forFeature('stripe_gateway', {
          baseUrl: 'https://api.stripe.com/v1',
          idempotency: { header: 'Idempotency-Key', auto: true },
          retry: { methods: ['GET', 'POST'] },
        }),
      ],
      module: PaymentGatewayModule,
      providers: [
        { inject: options.inject, provide: PAYMENT_GATEWAY_OPTIONS, useFactory: options.useFactory },
        { provide: PAYMENT_GATEWAY_PORT, useClass: StripePaymentGatewayAdapter },
      ],
    }
  }
}

// domains/billing/src/adapters/payment-gateway/stripe/stripe.adapter.ts
@Injectable()
export class StripePaymentGatewayAdapter implements PaymentGatewayPort {
  constructor(
    @InjectHttpClient('stripe_gateway') private readonly httpClient: HttpClient,
    @Inject(PAYMENT_GATEWAY_OPTIONS) private readonly paymentGatewayOptions: PaymentGatewayOptions,
  ) {}

  async refund(input: RefundInput): Promise<Refund> {
    const response = await this.httpClient.post<StripeRefund>('/refunds', {
      body: { amount: input.amount, payment_intent: input.provider_payment_id },
      headers: { authorization: `Bearer ${this.paymentGatewayOptions.stripe.secretKey}` },
      retry: false,
    })

    return toRefund(response.data)
  }
}
```

> `HttpModule.forRoot({ defaults })` at the root is optional — only to change the defaults of every client. The client itself always lives in the adapter's module, and a client name is registered once per app: two adapters that reach the same provider name their clients apart (`stripe_gateway`, `stripe_payment`). **[ADP-4]**

### ❌ Never do

```typescript
// ❌ [PRJ-6] a zod schema over a provider's payload — an adapter keeps types: the
// real payload is not always what the provider documents, so a schema fails on what works
const charge = chargeSchema.parse(await stripe.charges.retrieve(id))

// ❌ [ADP-2] service using the concrete implementation directly (must go through the interface/Symbol)
constructor(private readonly stripe = new StripeAdapter()) {}

// ❌ [ARC-LAY-2] a use-case importing from adapters/ — it depends on the port's Symbol
import { PaymentService } from '../../../adapters/payment/payment.service.js'

// ❌ [ADP-L1] an adapter in a delivery app or a package, or a port under support/
// apps/api/src/adapters/payment/…   packages/payment/…   domains/billing/src/support/ports/…

// ❌ [ADP-L1] a port flat in ports/ — each port has its own folder, named for it
// domains/billing/src/ports/payment.port.ts   → domains/billing/src/ports/payment/payment.port.ts
// domains/billing/src/ports/payment.types.ts  → domains/billing/src/ports/payment/payment.types.ts

// ❌ [ADP-7] a port another domain answers — the action is a flow, which calls both domains
{ provide: SEAT_LIMIT_PORT, useExisting: GetSeatLimitUseCase }

// ❌ [ADP-7] a port over storage — inject the library's StorageService
export const DOCUMENT_STORAGE_PORT = Symbol('DOCUMENT_STORAGE_PORT')

// ❌ [ADP-L1] a second interface inside adapters/ — the port in src/ports/{name}/ is the one contract
// domains/billing/src/adapters/payment/payment.adapter.interface.ts

// ❌ [ARC-LAY-8] an adapter or its module reading the app's config — it takes the options its domain's module received
HttpModule.forFeature('stripe_gateway', (config) => ({ headers: { authorization: `Bearer ${config.get('STRIPE_SECRET_KEY')}` } }))

// ❌ [ADP-3] adapter knowing the domain schema
import { productSchema } from '@acme/catalog'

// ❌ [ADP-5] provider if/switch scattered around (use Record<Provider, IAdapter>)
if (provider === 'STRIPE') { /* ... */ } else if (provider === 'PAGARME') { /* ... */ }

// ❌ [ADP-4] creating the client INSIDE the concrete implementation (it must receive it via DI)
class StripeAdapter { private client = new Stripe(process.env.STRIPE_SECRET_KEY) }

// ❌ [ADP-6] wrapping a @turystack lib in your own adapter — register the module at the root and inject the service
export const IAM_SENDER = Symbol('IAM_SENDER')
export class EmailIamSender implements IamSender {
  constructor(private readonly notificationService: NotificationService) {}
}
export const CACHE_ADAPTER = Symbol('CACHE_ADAPTER')
export class LibCacheAdapter implements CacheAdapter {
  constructor(@Inject(CacheService) private readonly cacheService: CacheService) {}
}
```

**Resilience belongs to this boundary.** The adapter is where the call leaves
the process, so the timeout, the retry policy and the circuit breaker are
declared there — never at the call site, and never on the port, which is only
an interface. For an HTTP provider they are configured on the client, in its
`HttpModule.forFeature` options; the decorators of
`@turystack/nestjs-resilience` are for non-HTTP work (an SDK, a socket) and are
never stacked on an `HttpClient` call (`RSL-3`). `14-resilience.md` owns the
decision of what to apply, how to size the budget and when an operation
degrades instead of failing (`RSL-1`, `ARC-RES-1`).

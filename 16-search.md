# Search

**Concept.** A search index is a derived read of data a domain already owns.
This section answers what that costs in a Turystack backend: **who scopes it**,
**who reads it**, **who writes it**, **how it changes shape** — and the first
question, asked before the others: **is this a search at all, or a list?**

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · NestJS ·
> `@turystack/nestjs-search`. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-backend-pattern` ›
> *How a section is written*.

---

**Rules defined here:** `SRC-1` · `SRC-2` · `SRC-3` · `SRC-4` · `SRC-5` — the
law is the *Invariants* table below; every ❌ item cites the id it violates.

## 🌐 Generic pattern (portable — stack-independent)

**SRC-5 — a list is not a search, and the choice comes first.**

A list answers "the rows that match these columns": a status, a range of
dates, an id, a name that starts with what was typed. The database already
answers that exactly, with the row's own consistency. A search answers "the
documents most like these words": ranked by relevance, tolerant of a typo or
a plural, across several fields or several entities, with counts per
facet. Building a search for a list buys a second copy of the data, a write
path and a staleness window for nothing; stretching a list into a search
(`LIKE '%term%'` over five columns) buys a scan that orders nothing.
**[SRC-5]**

| The screen needs | It is |
|---|---|
| filter by status, date, amount; sort by a column; find by id or code | a list |
| "starts with" or "contains" on one or two columns, no ranking | a list |
| free text, best match first | a search |
| typo, plural, stemming | a search |
| several entities in one box (product + brand + category) | a search |
| counts per value beside a free-text match (facets) | a search |
| a count per status, kind or boolean value beside a list (tabs, KPI cards) | a list, with its counts read (`CTL-13`) |

**SRC-1 — the index is scoped, and the scope comes from the token.**

`ARC-SEC-1` holds for a search exactly as for a list, with one thing worse: a
facet count leaks across tenants even when no document does. So the tenant is
part of the index's declaration, not a filter someone remembers, and every
query takes it from the authenticated context. **[SRC-1]**

**SRC-2 — one port reads the index.**

A search engine's query language, its client and full-text SQL are
infrastructure (`ARC-LAY-8`). Behind one port they get one tenant check, one
translation of the list grammar (`ARC-CTR-8`), one error catalogue and one
span. A second client somewhere else is a second implementation of each — and
the one that forgot the tenant is the one nobody tested. **[SRC-2]**

**SRC-3 — the request never writes an external index.**

An external index is a read replica (`ARC-CON-9`). Writing it from the request
puts a second system on the request's latency and availability, and splits the
write across two stores with no transaction between them: the row commits,
the index call times out, the two disagree until someone notices. A background
handler reacting to the change retries, dead-letters and replays instead
(`ARC-IDM-1`). An index the database derives in the same transaction — a
generated column — needs no write at all. **[SRC-3]**

**SRC-4 — a mapping change is a new index, swapped in.**

An engine cannot change how a field is analyzed in place, and a partial edit of
a live index serves a mix of two mappings. The change is a new version built
beside the old one and an atomic swap of the alias the queries read; the old
version stays until the new one is proven, so rolling back is a swap too.
**[SRC-4]**

### Invariants (the law the gates enforce)

| ID | Law (one line) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|
| SRC-1 | Every index declares its tenant, and every query passes the tenant from the token's scope — never from the body, a DTO, the query or the params | constitutional | `gate:search-tenant` | Mechanisms / ❌ |
| SRC-2 | An index is read only through the search port, with the list grammar's schemas; no engine client, engine REST call or full-text SQL outside the library's adapters | constitutional | `gate:search-client-boundary` | ❌ |
| SRC-3 | An external index is written only by a background handler reacting to the change, never on a request path; an index derived in the row's own transaction takes no write | constitutional | `gate:search-write-in-worker` | Writes / ❌ |
| SRC-4 | A mapping change ships as a reindex into a new version behind the alias, never an in-place edit of the live index | constitutional | `manual` | Reindex / ❌ |
| SRC-5 | A list over columns (exact, range, prefix) is `findPage`, its closed-set slice counts `GET /{resources}/counts` (`CTL-13`); free text with relevance, typos, facets or several entities is a search | constitutional | `manual` | List or search / ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack backend expresses them.

| ID | Law | How this stack expresses it |
|---|---|---|
| `ARC-SEC-1` | Scope comes from the authenticated context. | `tenant: input.organization_id`, filled by the controller from `@AuthenticatedProfile()` (`SRC-1`) |
| `ARC-CTR-8` | One list grammar at every edge. | `SearchService.query` takes the query-dsl `search`, filters, sort and pagination as parsed; the response is `PaginatedResponse` |
| `ARC-LAY-8` | Infrastructure covered by a lib is used directly. | `SearchService` from `@turystack/nestjs-search`, never a wrapper and never a second client (`SRC-2`) |
| `ARC-CON-9` | A read replica is derived; every write declares what it invalidates. | the domain event or the stream is the invalidation; the worker re-indexes (`SRC-3`) |
| `ARC-DAT-5` | A derived copy inherits its source's lifetime. | an erased row is removed from the index by the same worker; during a reindex the removal also leaves a tombstone in the loading version, so the load cannot resurrect it |
| `ARC-IDM-1` | Every asynchronous operation assumes duplicate delivery. | `index` is keyed by the document's id: a replay overwrites, never duplicates |
| `ARC-RES-9` | No code handles a failure of our own infrastructure. | the search fails with the engine's error; no operation falls back to a `LIKE` over the table |

---

## 🛠️ Project-specific (TypeScript · NestJS · @turystack/nestjs-search)

> Registration, adapter options, the engines' settings and the error catalogue
> belong to the library's documentation. This section decides **when to reach
> for it, where each piece lives, and who may call what**.

### Where it lives

| | Lives in |
|---|---|
| The index (`defineIndex`) | `domains/<name>/src/search/<index>.index.ts` — the domain that owns the data, like a `defineEvent` |
| The query | a use-case of that domain, injecting `SearchService` |
| The write (OpenSearch, Elasticsearch) | a use-case only a handler calls: `@Handler('eventbridge-sqs', { event })` on the domain event for a Postgres table, `@Handler('dynamodb-stream', { table })` for a DynamoDB one (`DST-1`) |
| The write (PostgreSQL) | none — `searchIndexSql(index)` in a custom migration adds the generated columns |
| The registration | `SearchModule.register` once, at the app root, with every index the app queries |
| The entity page's declaration | `turystack-modeling-pattern` › *Search index*; the docs page per index, `turystack-blueprint` › Data Modelling |

### List or search

`SRC-5` decided, per screen. A list stays `findPage` with its `search` param
(`05-repositories.md` › *Lists*, `REP-L1`): `contains`, `starts_with` and
`exact` over the columns the query names, where accents and case never count.
A search is `SearchService.query`,
and the adapter follows the volume — PostgreSQL (`tsvector` + `pg_trgm`) by
default, OpenSearch when relevance or volume outgrow it, Elasticsearch where a
project already runs one. Changing the adapter changes no use-case.

### Mechanisms per rule

- **SRC-1** — `defineIndex` refuses an index without `tenant` at boot, and
  refuses the tenant as a declared field, so no request can filter or facet by
  it. The query's `tenant` is the use-case input's scope, which the controller
  filled from `@AuthenticatedProfile()`; the adapter refuses a query without
  one (`search.tenant_required`).
- **SRC-2** — `SearchService.query` and `queryMany` take the parsed query-dsl
  values, mapped name → field the way `findPage` maps name → column. The
  engine REST calls and the full-text SQL exist only inside the library's
  adapters; the PostgreSQL migration comes from `searchIndexSql`, never
  hand-written.
- **SRC-3** — `index`, `remove`, `bulk` and `reindex` are called from a
  use-case a handler reaches, never one a controller reaches. On PostgreSQL
  they are no-ops: the index is generated with the row, in its transaction.
- **SRC-4** — `search.reindex(index, batches)` builds `<name>-v<n+1>`, marks
  it pending, loads it create-only and swaps the alias; the old version stays
  for a rollback. On PostgreSQL a field change is a migration:
  `dropSearchIndexSql`, then `searchIndexSql`.

### Query

```typescript
// domains/catalog/src/use-cases/product/search-products/search-products.ts
@Injectable()
export class SearchProductsUseCase {
  constructor(private readonly searchService: SearchService) {}

  async execute(input: SearchProductsInput) {
    const { query } = input

    return this.searchService.query(productIndex, {
      tenant: input.organization_id,
      search: query.search,
      filters: { status: query.status, price_cents: query.price },
      sort: query.sort,
      pagination: query.pagination,
      facets: ['brand'],
    })
  }
}
```

### Writes

```typescript
// apps/workers/src/domains/catalog/consumers/index-product.handler.ts
@Handler('eventbridge-sqs', {
  events: [ProductCreated, ProductRenamed, ProductPriceChanged, ProductArchived],
})
export class IndexProductHandler {
  constructor(private readonly indexProductUseCase: IndexProductUseCase) {}

  async execute({ data }: { data: { product_id: string } }) {
    return this.indexProductUseCase.execute(data)
  }
}
```

```typescript
// domains/catalog/src/use-cases/product/index-product/index-product.ts
@Injectable()
export class IndexProductUseCase {
  constructor(
    @InjectRepository('product') private readonly productRepository: Repository<'product'>,
    private readonly searchService: SearchService,
  ) {}

  async execute(input: { product_id: string }) {
    const product = await this.productRepository.findById(input.product_id)

    return product
      ? this.searchService.index(productIndex, toProductDocument(product))
      : this.searchService.remove(productIndex, input.product_id)
  }
}
```

Only the handler calls it. A deleted row leaves the index too (`ARC-DAT-5`), and a replay overwrites by key. The use-case reads the row instead of trusting the event's copy, so a late or
replayed event indexes the current state, never an old one.

### Reindex

```text
mapping changed     →  search.reindex(productIndex, batchesFromTheSource())
                       product-v3 built, marked pending (product-pending)
                       loaded create-only beside product-v2
                       tombstones purged; alias product → product-v3, atomically
                       product-v2 kept until v3 is proven (dropOld: false)
```

The worker keeps running during the load. While a version is pending, every
live upsert is written to it too and every removal leaves a tombstone there, so
the load never overwrites a newer copy nor brings back a deleted row. A second
reindex of the same index fails with `search.reindex_in_progress` (409).

### ❌ Never do

```typescript
// ❌ [SRC-1] an index without a tenant — every query reads every tenant's documents
export const productIndex = defineIndex('product', { schema, fields, language: 'pt-br' })

// ❌ [SRC-1, ARC-SEC-1] the tenant from the request body
return this.searchService.query(productIndex, { tenant: body.organization_id, search: body.search })

// ❌ [SRC-2] a second client beside the adapter
import { Client } from '@opensearch-project/opensearch'

// ❌ [SRC-2] the engine's REST API by hand
await fetch(`${node}/product/_search`, { method: 'POST', body })

// ❌ [SRC-2] full-text SQL outside the adapter
sql`SELECT * FROM product WHERE search_document @@ websearch_to_tsquery('portuguese', ${term})`

// ❌ [SRC-3] indexing from the use-case the controller calls
const productCreated = await this.productRepository.insert(input)
await this.searchService.index(productIndex, productCreated) // the API now fails when the cluster does

// ❌ [SRC-4] editing the live index's mapping in place
await fetch(`${node}/product/_mapping`, { method: 'PUT', body: newMapping })

// ❌ [SRC-5] a search engine for a status filter and a date range
return this.searchService.query(orderIndex, { tenant, filters: { status: query.status } })

// ❌ [SRC-5] a list stretched into a search: contains over five columns, ranked by nothing
search: { term: query.q, mode: 'contains', fields: ['name', 'description', 'brand', 'sku', 'tags'] }
```

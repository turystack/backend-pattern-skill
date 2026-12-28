# Storage

**Rules defined here:** `STG-1` … `STG-9`.

## What it is for

Where the product's files live and who may put one in or take one out. Each
file is an object in the project's one bucket, held by exactly one row of the
domain that needs it (`turystack-modeling-pattern` › `TAB-13`): a **private** file by its key, in the
`<purpose>_storage_key` column, read only through `sign-download`; a
**public** file by its full URL in the project's own storage, in the
`<purpose>_url` column, read as stored. In a jsonb list of files the item
carries `storage_key` or `url` by the same rule.
Storage is a flow, not a model: `@turystack/nestjs-storage` serves the two
routes a person uses — `sign-upload` and `sign-download` — on each audience's
surface (`/api/v1/<audience>/files/…`), and the owning domain commits the
object in its own write. A private key says by itself whose file it is, so the
download route checks the key and reads no row.

## The model

```text
owning row ─── <purpose>_storage_key ───> object in the bucket (private; 1 : 0..1 per purpose)
  invoice.document_storage_key
  data_transfer_job.source_storage_key
  data_transfer_job.result_storage_key
owning row ─── <purpose>_url ───────────> object in the bucket, served by the CDN (public)
  user.avatar_url
  store.logo_url
```

An object is held by exactly one row, in one column. A purpose is one context
of the catalogue and names the one column that holds its keys.

- `invoice.document_storage_key` null means the PDF is not rendered yet.
- `data_transfer_job.source_storage_key` null means the job is an export; an import always holds its uploaded file.
- `data_transfer_job.result_storage_key` null means the export has no file yet, or the job is an import.

## The tables

**No table — by owner decision.** Every fact a `file` table would hold already
has an owner: the owning row (scope, lifetime, authorization, `created_by`) or
the bucket (name in metadata, type and size via the policy and `headObject`).

Key layout:

```text
final   organizations/<organization_id>/<slug>/<owning row id>/<uuid><ext>   owner: 'organization' — targetId = organization, secondaryTargetId = owning row
temp    temp/<user_id>/<slug>/<uuid><ext>

context                          column                                 written by           offered on   audience → permission                                         types                    ceiling
invoice_document                 invoice.document_storage_key           billing, at issue    download     console → console:billing.read · backoffice → backoffice:billing.read   application/pdf   10 MB
data_transfer_source_<resource>  data_transfer_job.source_storage_key   the person (upload)  upload       <audience> → <audience>:<resource>.import                     csv · json · jsonl       25 MB
data_transfer_result_<resource>  data_transfer_job.result_storage_key   export worker        download     <audience> → <audience>:<resource>.export                     csv · json · jsonl       100 MB
```

In the catalogue a context writes only what is its own — the slug comes from
the name (`invoice_document` → `invoice-document`), `owner` builds the `STG-3`
key, `accept` names the types, and each audience maps straight to its
permission, each on its own key (a key joining audiences with a comma fails
the boot):

```ts
export const storageContexts = defineStorageContexts({
  invoice_document: {
    visibility: 'private',
    owner: 'organization',
    accept: 'pdf',
    maxSizeBytes: mebibytes(10),
    download: {
      console: 'console:billing.read',
      backoffice: 'backoffice:billing.read',
    },
  },
})
```

All are private. A product's public purpose (an avatar, a logo) declares
`visibility: 'public'` and its column is `<purpose>_url` (`turystack-modeling-pattern` › `TAB-13`). "Offered on" is the route the context declares, and for each
audience that may use it, the permission that audience checks there (`STG-2`).
One purpose is one context, whatever the audiences: a second audience is one
more entry in the context's `upload` / `download`, never a second context over
the same column — billing's invoice PDF is one context read by the console and
the backoffice, each with its key. Data transfer keeps one context per resource
of its catalogue (`turystack-modeling-pattern` › `DTR-2`), since each resource has its own permission and
ceiling. A product adds its own purposes to the same catalogue. A data
transfer context's ceiling is its resource's `max_file_size` (25 MB and 100 MB
above are the defaults); the export worker fills its result through the
multipart signing, never through a presigned POST.

Upload and download:

1. The client calls its audience's `POST /api/v1/<audience>/<path>/sign-upload` with the context, the file's type and its size; that audience's body schema carries each context it offers, with its accepted types and ceiling, so the app's generated SDK has them. The route checks the session belongs to the audience, the context offers `upload` on it and the person holds the audience's permission for it, and signs a temp key for that person (context lifetime, 300 s default; type and size fixed in the policy too).
2. The client POSTs the bytes to the presigned upload, then submits the owning domain's write with the temp key.
3. That write authorises operation plus resource, calls `commitUpload` with the session's person (owner check, exists?, copy to the final key) outside any transaction, writes the key on its row — or, for a public context, the `url` the commit answers — then deletes the temp object. A public column may also be sent the URL it already shows, or another URL of the project's storage under the context's folder for that row (`<publicBaseUrl>/<root>/<targetId>/<slug>/<secondaryTargetId>/<basename>`); any other URL is refused with the domain's own 400.
4. A server-produced file (invoice PDF, export) is written straight at its final key with `writeObject`, then the key on the row.
5. For a download, the client calls its audience's `POST /api/v1/<audience>/<path>/sign-download` with the context and the key the row's read answered; the route checks the context offers `download` on that audience, the person holds the audience's permission, the key is one this context writes, and its organization is the session's — else 404, naming nothing.
6. The route signs a presigned GET (60 s), with the name the file was uploaded with. The client opens it, and it is never stored or logged. A download that needs the row — one only its requester may open, or an audited one — is a route of the owning domain instead: it loads the row, decides, and calls `StorageService.signDownload({ key, fileName })`.

## Invariants

| ID | Law (one line) | Class | Gate |
| --- | --- | --- | --- |
| STG-1 | Storage has no table. An object is the value of exactly one column on the one row that owns it (`turystack-modeling-pattern` › `TAB-13`): `<purpose>_storage_key` for a private context, `<purpose>_url` — its full URL in the project's own storage — for a public one; a jsonb list item carries `storage_key` or `url` the same way. Another domain never reads the key from the owner's table (`ARC-LAY-4`). | constitutional | `gate:model-key-naming` · `manual` |
| STG-2 | Every purpose is one context of the single `defineStorageContexts` catalogue, registered at the root: visibility, slug, types, ceiling, lifetime, key layout and access fixed there. Access is `upload` and `download`, each a map by audience — `{ customer: 'customer:x.y', console: 'console:x.y', backoffice: 'backoffice:x.y' }`, each audience on its own key, since a comma-joined key fails the boot (the `{ permission }` value is still accepted) — naming every audience that may use the route and the permission (or any-of list) that audience checks, inside its own namespace; an audience not named is not offered the context. A second audience is one more entry, never a second context over the same column; a second resource with its own permission or ceiling is its own context. A context without `upload` is never uploaded by a person, without `download` never downloaded. Canonical contexts are private; a public one stores the full URL the commit answers (`commitUpload().url`, i.e. `publicUrlOf(key)`) in its `<purpose>_url` column and the read answers it as stored — moving the CDN is then a migration of those URLs, the cost this rule accepts. | constitutional | `manual` |
| STG-3 | A final key is `organizations/<organization_id>/<slug>/<owning row id>/<uuid><ext>`; a temp key is `temp/<user_id>/<slug>/<uuid><ext>`. | constitutional | `manual` |
| STG-4 | A person's upload is signed only by the lib's generic `sign-upload` route, which the lib registers on each audience the catalogue names (`routes.audiences`, `/api/v<version>/<audience>/<path>/sign-upload`, operationId `signUploadUrl`) and on no other: the session belongs to the audience, the context offers `upload` on it, the person holds that audience's permission for it (`ARC-SEC-3`), and the temp key is signed for the session's person (`ARC-SEC-1`). One object, context lifetime (300 s default), fixed type and ceiling — both published in each audience's route schema per context it offers, and declared in the project's contract by `storageRoutes`, so each app's generated contract carries them (`ARC-CTR-1`). No domain writes its own sign route. | constitutional | `manual` |
| STG-5 | The owning domain's write authorises operation plus resource (`ARC-SEC-3`) and accepts only a temp key of the session's person and the purpose's slug — `commitUpload` with the session's person as `ownerId` refuses any other (403) — or, for a private context, a key the row already holds; for a public context, a URL of the project's own storage (`publicUrlOf` of the context's folder for that row) with a plain basename and nothing after it. Anything else is refused — the lib's 403 for a key, the domain's catalogue 400 for a URL — so a client never points a row at someone else's object or at another host. It commits outside any transaction (`ARC-CON-3`) — a step before the transactional write when the write runs in one —, writes the key or the URL, deletes the temp object; on failure it deletes the final object. | constitutional | `manual` |
| STG-6 | A file the product produces (invoice PDF, export) is written by the owning domain directly at its final key with `writeObject`, within the context's type and ceiling, before the key goes on its row; no temp key, no presigned upload. | constitutional | `manual` |
| STG-7 | A download is signed only by the lib's generic `sign-download` route on the audience that asks (`/api/v<version>/<audience>/<path>/sign-download`, operationId `signDownloadUrl`, declared in the contract by `storageRoutes`), for a context that offers `download` on that audience and a person who holds that audience's permission for it. The body is `{ context, key }`: the key must match the context's own layout and carry the session's organization, an audience that acts for every organization declaring `anyOrganization: true` (`ARC-SEC-3`, `SCP-7`); a temp key, another context's, another organization's and a vanished object all answer 404 alike, never naming the key. The key is the capability, so it is answered only by reads that authorise the row. A file restricted beyond the permission, or whose download is audited (`turystack-modeling-pattern` › `ADT-2`), is served by a route of its domain, which loads the row, records, and calls `signDownload`; its context offers no `download`. A presigned GET, 60 s default; the URL is never stored, logged, cached or notified (`turystack-modeling-pattern` › `NTF-12`). | constitutional | `manual` |
| STG-8 | The upload policy enforces only declared type and ceiling; the backend re-decides from the bytes before writing the key (`turystack-frontend-pattern` › `UPL-3`). A parsed file is judged by its parser; a served one is checked with `getObject` before commit. An image purpose with pixel limits declares them as the context's `imageBounds`, with the numbers of the form's `ImageSchema`; `commitUpload` measures the header from a ranged read before the copy and refuses an unreadable one (400 `storage.invalid_image`) or one outside them (400 `storage.image_dimensions_not_allowed`). | constitutional | `manual` |
| STG-9 | An object lives as long as its reference, kept indefinitely (`ARC-DAT-1`). Withdrawal with `deleted_at` keeps it; a hard delete or replaced key deletes the old object after commit (`ARC-DAT-4`). Erasure reaches it only through its row (`ARC-DAT-3`). | constitutional | `manual` |

## Across domains

- Offers no domain: no `domains/storage`, no operation, no published fact; the two routes per audience come from the lib's registration and reach the contract through `storageRoutes`, and `StorageService` is global and injected (`ARC-LAY-8`); a project writes no storage code of its own.
- Billing writes the invoice PDF at issue; `invoice_document` serves it to the console and the backoffice, each with its own permission; the key reaches a person only in the invoice that audience's read authorises (`turystack-modeling-pattern` › `BIL-2`, `turystack-modeling-pattern` › `BIL-20`).
- Data transfer takes `data_transfer_source_<resource>` by person upload; the source is never offered for download.
- Data transfer's worker writes `data_transfer_result_<resource>`; only the requester may open it (`turystack-modeling-pattern` › `DTR-1`), so the context offers no `download`: the domain's own route loads the transfer, checks the requester and the resource's export permission, and calls `signDownload`.
- A sensitive download is an audit action the owning domain declares, e.g. `export_downloaded` (`turystack-modeling-pattern` › `ADT-3`), published by the domain's own download route, before the URL returns.
- Notifications never carry a link: the app calls `sign-download` on click (`turystack-modeling-pattern` › `NTF-12`).
- Product domains add their own purposes, each with its column on the owning row: `<purpose>_storage_key` when private, `<purpose>_url` when public.

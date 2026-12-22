# API Contract

Created: 2026-05-06
Last Reviewed: 2026-12-22

## Purpose

Describe the public contract of the eBL API: how routes are organized, how
clients authenticate and authorize, what the error envelope looks like, and
which conventions apply to pagination, filtering, and request/response shapes.
The authoritative source for every fact below is the code in
[ebl-api](https://github.com/ElectronicBabylonianLiterature/ebl-api/); when
they disagree the code wins.

## Versioning Posture

The API is currently served as a single active surface, **without a URI
version prefix** (no `/v1/...`). Any future breaking change requires explicit
versioning per
[Lifecycle and Compatibility](./04-lifecycle-and-compatibility.md).

## Route Organization

Routes are registered per domain via `create_*_routes` functions in each
`ebl/<domain>/web/bootstrap.py`. Endpoint families and their owning modules:

| Endpoint family | Owning modules |
|---|---|
| `/texts*`, `/textsearch`, `/corpus/*`, `/lemmasearch` | `ebl/corpus/web`, `ebl/corpus/application` |
| `/fragments*`, `/folios*`, `/genres`, `/periods`, `/statistics`, `/findspots` | `ebl/fragmentarium/web`, `ebl/fragmentarium/application` |
| `/words*`, `/signs*`, `/lemmas` | `ebl/dictionary/web`, `ebl/signs/web`, `ebl/lemmatization/web` |
| `/bibliography*`, `/afo-register*`, `/dossiers*`, `/provenances*` | `ebl/bibliography/web`, `ebl/afo_register/web`, `ebl/dossiers/web`, `ebl/provenance/web` |
| `/images*`, `/markup`, `/cached-markup` | `ebl/files/web`, `ebl/markup/web` |
| `/media*` (when enabled) | `ebl/media/web` |

The full machine-derived inventory (URI, resource class, methods, scope
guards) lives next to the code; treat the bootstrap modules and resource
classes as the authoritative route catalog.

## Authentication

- Tokens: RS256 JWTs verified by `Auth0Backend`
  (`ebl/users/infrastructure/auth0.py`).
- Required claims include `openid`; signature, `exp`, and `iat` are checked.
- After verification the user profile is enriched from Auth0's `userinfo`
  endpoint.
- A `NoneAuthBackend(Guest)` fallback supports anonymous access to public
  routes.
- Granted scopes are merged from the token's `scope` claim (space-delimited
  string) and `permissions` claim (string array) in
  `Auth0User.get_scopes`.

## Authorization Model

Three guard styles are used at the resource level:

1. **Fixed scope guard** — `require_scope(..., "<scope>")`. The scope name
   follows a `<verb>:<object>` convention. Examples:
   - `write:texts`, `write:bibliography`, `write:words`
   - `transliterate:fragments`, `lemmatize:fragments`, `annotate:fragments`
   - `create:proper_nouns`
2. **Dynamic fragment-read guard** — `require_fragment_read_scope`.
   Evaluates per-fragment access from repository metadata (scope name pattern
   `read:<fragment-group>-fragments`).
3. **Dynamic folio guard** — `require_folio_scope`. Evaluates
   `read:<folio>-folios` permissions.

### Authorization Coverage

| Scope or guard | Routes |
|---|---|
| `annotate:fragments` | `POST /fragments/{number}/annotations` on master, both GET and POST for [media-bound sign annotations](#media-bound-sign-annotations) |
| `create:proper_nouns` | `POST /words/create-proper-noun` |
| `lemmatize:fragments` | `/fragments/{number}/collect-lemmas`, `/fragments/{number}/lemma-annotation`, `/fragments/{number}/lemmatization`, `/texts/{...}/chapters/{...}/lemmatization` |
| `read:<folio>-folios` (dynamic) | `/folios/{name}/{number}`, `/fragments/{number}/pager/{folio_name}/{folio_number}` |
| `read:<fragment-group>-fragments` (dynamic) | `/fragments/{number}`, `/fragments/{number}/photo`, `/fragments/{number}/scopes`, `/fragments/{number}/thumbnail/{resolution}` |
| `transliterate:fragments` | `/fragments/{number}/{archaeology,colophon,date,dates-in-text,edition,genres,match,named-entities,references,script}` |
| `write:bibliography` | `/bibliography`, `/bibliography/{id_}` |
| `write:texts` | `/texts/{...}/chapters/{...}/{alignment,import,lines,manuscripts}` |
| `write:words` | `/words/{object_id}` |

Media list and binary reads use the requested fragment's existing access
policy; they are not universally public or universally login-only. Other
routes must be checked against their current bootstrap/resource definitions
before treating them as unscoped.

### Configuring Scopes

A scope is defined in three places that must stay in sync:

1. The `ScopeItem` enum in
   [`ebl/common/domain/scopes.py`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/common/domain/scopes.py)
   \u2014 the backend source of truth.
2. The `Folio` class in
   [`src/fragmentarium/domain/Folio.ts`](https://github.com/ElectronicBabylonianLiterature/ebl-frontend/blob/master/src/fragmentarium/domain/Folio.ts)
   \u2014 used by `SessionContext.isAllowedTo*` to gate the UI. See
   [frontend-docs/02-data-and-api.md \u2014 Scope-Gated UI](../frontend-docs/02-data-and-api.md#scope-gated-ui).
3. The Auth0 tenant \u2014 each scope must be defined on the API
   (`Applications > APIs > Dictionary > Permissions`) and granted to the
   relevant role (`User Management > Roles`).

Scopes whose name matches `OPEN` / `isOpen` are public; restricted
scopes use `RESTRICTED` / `isOpen = false` in the source code and the
actual gate is enforced by Auth0 role membership.

## Error Mapping

Global error handlers are registered in `ebl/error_handler.py`. Mapping:

| Exception | Handler | HTTP status |
|---|---|---|
| `Exception` | `unexpected_error` | 500 Internal Server Error |
| `AlignmentError` | `unprocessable_entity` | 422 Unprocessable Entity |
| `DispatchError` | `unprocessable_entity` | 422 Unprocessable Entity |
| `LemmatizationError` | `unprocessable_entity` | 422 Unprocessable Entity |
| `DataError` | `unprocessable_entity` | 422 Unprocessable Entity |
| `NotFoundError` | `not_found_error` | 404 Not Found |
| `DuplicateError` | `duplicate_error` | 409 Conflict |
| `falcon.HTTPError` | `http_error` | passthrough |
| `falcon.HTTPStatus` | `http_error` | passthrough |

Authentication and authorization failures are surfaced by Falcon's auth
middleware as the standard 401/403 responses.

Domain error messages are intended to be stable and user-oriented; do not
embed sensitive internals (stack traces, secrets, internal IDs not part of
the contract) in raised exception messages.

## Request and Response Shape

Contracts are layered:

1. **Resource layer** (`ebl/<domain>/web/*.py`) parses route/query/body
   inputs and triggers schema validation.
2. **Schema layer** — Marshmallow schemas under
   `ebl/<domain>/application/*schema*.py` (and selected web-specific
   schemas) load JSON to domain objects and dump domain objects back to
   JSON. The dump shape is the public response contract.
3. **Domain layer** enforces invariants on the loaded objects.
4. **Infrastructure layer** maps to/from MongoDB documents; persisted field
   names may differ from API field names where schemas use data-key mapping.

Schema hotspots used by clients:

- Corpus: `ebl/corpus/application/schemas.py`,
  `ebl/corpus/web/chapter_schemas.py`, `ebl/corpus/web/text_schema.py`.
- Fragmentarium: `ebl/fragmentarium/application/fragment_schema.py`,
  `ebl/fragmentarium/web/dtos.py`, plus feature-specific files in
  `ebl/fragmentarium/application/`.
- Transliteration: token/line/text schemas under
  `ebl/transliteration/application/`.
- Common query layer: `ebl/common/query/query_schemas.py`,
  `ebl/common/query/query_result.py`.

To trace one endpoint end to end:

1. Find its registration in the domain's `bootstrap.py`.
2. Open the resource class and locate the matching `on_<method>` handler.
3. Follow `schema.load(...)` / `schema.dump(...)` calls.
4. Follow the service call into the application layer.
5. Read the repository call in the infrastructure layer.

## Pagination, Filtering, and Sorting

Query/listing endpoints in this codebase use the helpers in
`ebl/common/query/`:

- Query parameters are parsed via
  `ebl/common/query/parameter_parser.py`.
- Result envelopes are defined by
  `ebl/common/query/query_result.py` (and the related schemas).
- Filter dimensions are domain-specific (for example transliteration
  patterns, lemma filters, museum/provenance, periods, genres, dates).

There is no global page-size or cursor convention enforced across all
endpoints; each query resource declares the parameters it accepts. New
listing endpoints should follow the patterns established in
`ebl/fragmentarium/web/fragments.py` (`/fragments/query`) and
`ebl/corpus/web/chapters.py` (`/corpus/query`).

## Media Reads

`MEDIA_API_ENABLED=false` is the default. Enabling it and restarting the API
registers the media routes and enriches fragment/query responses with
`mediaSummary`. Disabling it restores the existing route and response shape.
On [API master](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/1f9802421d2f51849e9a8960c802f4395bd5726d/ebl/fragmentarium/web/bootstrap.py),
legacy photo and thumbnail routes remain available in either mode.

The canonical endpoints are:

- `GET /media?fragment=K.1`
- `GET /media/{media_id}/file?fragment=K.1`
- `GET /media/{media_id}/display?fragment=K.1`
- `GET /media/{media_id}/thumbnail/{size}?fragment=K.1`

The `fragment` query parameter is required and percent-encoded so museum
numbers containing slashes round-trip through Falcon. List and binary reads
check the fragment's permissions first. A denied fragment returns HTTP 403.
For a readable fragment, the [media resources](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/1f9802421d2f51849e9a8960c802f4395bd5726d/ebl/media/web/resources.py)
also check each item's access scopes. Lists and `mediaSummary` omit restricted
items the caller cannot read. Requesting a binary for such an item returns
HTTP 404. Binary responses are private and non-cacheable and never expose
GridFS identifiers. SVG originals are attachment-only. The `/media` API is
read-only and exposes no replacement or deletion routes.

On master, `hasPhoto` reports legacy-photo availability independently of
imported media. Enrichment leaves `thumbnailPath` unchanged and does not add
it to fragment-detail or retrieve-all rows. The [planned gallery](https://github.com/ElectronicBabylonianLiterature/ebl-frontend/pull/894)
uses authorized media even when `hasPhoto` is true. It does not fall back
to legacy URLs on errors.

The sources of truth are the
[route registration](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/media/web/bootstrap.py) and
[resources](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/media/web/resources.py).
See [Operations](./05-operations.md#media-index-preparation-and-rollout) for
index preparation, migration verification, and gallery activation.

In API PR #869, [search rows](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/media/application/media_summary_dtos.py#L48-L68)
preserve the selected primary. Use `mediaSummary.primary.thumbnail` when
available. Otherwise, `mediaSummary.thumbnailMediaId` and
`mediaSummary.thumbnail` identify the first readable item in fragment order
with a small preview. Both fields are absent if none qualifies. Each item
prefers a [stored small thumbnail](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/media/application/media_summary_dtos.py#L104-L125)
over a published small JPEG. A medium preview alone does not qualify.

## Media-bound Sign Annotations

In API PR #869, GET and POST on [`/fragments/{number}/annotations`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/web/annotations.py)
require `annotate:fragments` and the enabled media API. Disabling it returns
HTTP 503. Responses are private, use `no-store` and vary by authorization.
[Access checks](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/application/annotation_target.py#L55-L92) return 403 for a denied
fragment and 404 for a missing, unreadable or non-photo item.

1. Select a `PHOTO` from `GET /media?fragment=K.1`. Check
   [`representations.original.annotationReady`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/media/application/media_schemas.py#L37-L74).
   Originals up to 40 MP must fit in 128 MiB. Larger photographs require
   verified native tiles, available for eligible JPEGs.
2. Pass the item's `id` as `mediaId` and its checksum-backed
   `representations.original.revision` as `revision` exactly once each on GET.
   The default `generateAnnotations=false` reads saved rows. Set it to
   `true` for unsaved proposals checked against the upright native image.
3. Compare the returned `textRevision` with the fragment GET before editing.
   A new set starts with `annotationRevision` zero and an empty list.
4. POST the [complete set](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/web/annotation_request_schema.py)
   with `fragmentNumber` matching the path, `mediaId`, `revision`,
   `textRevision`, integer `annotationRevision` and `annotations`. An empty
   list clears the set. Use the [incremented annotation revision](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/application/annotations_service.py#L210-L225)
   for the next save.

### Editing and save limits

Edit only `geometry` and `data` in each [annotation row](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/application/annotations_schema.py#L19-L74).
Supply finite `x`, `y`, `width` and `height` percentages within the upright
photo, with positive width and height. In `data`, include a unique nonempty
`id`, a `value` and a `path`. Set `type` to match the token.
A [linked path](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/application/annotation_validation.py)
contains up to 16 nonnegative integers and may occur once per photo.
For a [linked `HasSign` token](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/application/annotation_readings.py#L55-L60),
supply a nonblank `data.signName` matching any explicit sign.
Standalone boxes can share an empty path when their type permits it.

[Interactive limits](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/application/annotation_pixels.py#L25-L31) allow 4,096 rows.
New, resized, moved or missing crops may use 2.5 million pixels each and
32 million in total. Only encoded output exceeding 32 MiB can trigger a
[split into up to four batches](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/application/crop_stage.py#L32-L61). The server
processes native crops in tile order and returns them in annotation order.
All batches must succeed before the revision changes.

- GET returns HTTP 400 for missing or repeated photo selectors. On POST,
  [validation](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/web/annotation_request_schema.py#L36-L48)
  returns 400 when the only errors are missing top-level fields. Missing
  row geometry, malformed input, unknown fields, duplicate links and
  exceeded crop budgets return 422.
- HTTP 409 can indicate a changed photo, text or annotation revision,
  a linked value that no longer matches the text, unavailable source data
  or a historical binding that needs review.
  Reload the fragment and photograph and verify the binding before saving.
- For busy detector or raster workers, wait for the HTTP 503
  `Retry-After` delay before retrying.

### Paging sign images

Use `GET /signs/{sign_name}/images` for the overview or
`GET /signs/{sign_name}/images/cluster/{cluster_id}` for a cluster.
The [cluster request](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/signs/web/cropped_annotations.py) requires a
`script` name or abbreviation. Omitting it returns 400.

Start with `cursor=start`. Read `items` and URL-encode each non-null
[`nextCursor`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/application/sign_image_page.py#L37-L73) as `cursor` with the same
filters. Continue even after an empty page until `nextCursor` is null.
Each [page](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/application/cropped_annotations_service.py) rechecks visibility and
allows up to 64 candidates and 16 MiB of base64 image data. Restart to see
new results before the current position.

With `centroids_only=true&include_unclustered=true`, the overview includes
unclustered images and prefers a readable centroid per script and cluster.
The [cursor reader](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/infrastructure/sign_image_cursor.py)
scans windows of 256 candidates, skipping hidden or missing members. A
visible substitute retains its own `isCentroid` flag. The next window skips
the represented cluster. Individual images follow photo order, keyed by
fragment, photo and annotation. Availability and crop reads use the
[MongoDB primary](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/infrastructure/cropped_sign_images_repository.py)
to avoid skipping newly published crops during replication lag.

Legacy clients can use `offset=0` and `nextOffset` separately. Mixing
`offset` and `cursor` returns 422. Unpaged results remain arrays when
small enough. Larger requests return 422 and require paging.

## Dictionary Lemma Lookup and Correction

The [dictionary reliability rollout](https://github.com/ElectronicBabylonianLiterature/ebl-api/pull/851)
adds two routes:

- `POST /words/batch` is a public read that accepts `{"ids": [...]}` with up
  to 200 nonempty string IDs, each at most 1,024 characters. It matches IDs
  exactly, omits missing and repeated IDs, and returns an array of word
  records. Invalid payloads return HTTP 400. The legacy
  `GET /words?lemmas={comma-separated}` remains available.
- `POST /words/correct-proper-noun` requires `write:words`. It accepts
  `id`, `expectedLemma`, and the new `lemma` as strings. It trims and
  normalizes the new spelling to NFC and returns the saved word with its
  original ID and legacy spelling. It changes the guide word if it matched
  the old spelling. A stale claim or same-homonym collision with a complete
  existing lemma or legacy spelling returns HTTP 409. Invalid payloads
  return HTTP 400, an unknown ID returns HTTP 404, and a blank correction,
  an ineligible word, or unavailable transactional storage returns HTTP 422.

The correction and its changelog entry commit in a single transaction on
a MongoDB replica set or sharded cluster. A submitted spelling that already
matches leaves the word and audit history unchanged. When a word carries
`spellingRevision`, editors must include that value unchanged on
`POST /words/{id}`; omitting it or supplying a stale value returns HTTP 409.
Reload the word before retrying an edit rejected for a stale revision.

## Findspot Map Locations

Findspot responses from `GET /findspots` and the `archaeology.findspot` of
`GET /fragments/{number}` may include a read-only `mapLocation` object. API
clients must omit `findspot.mapLocation` when submitting archaeology updates
with `POST /fragments/{number}/archaeology`; supplying it returns HTTP 422
without writing an update. Curated map locations belong to the canonical
findspot read model, and the archaeology update response returns that stored
read model, including `mapLocation`.

The [schema](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/fragmentarium/application/map_location_schema.py)
and [domain model](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/fragmentarium/domain/map_location.py)
define polygon references, precision, match method, and source metadata.
`mapLocation` carries references to polygons, not polygon geometry. Invalid
enum values or malformed metadata are rejected; clients cannot write this
curated field through archaeology updates.

The [tablet map preview rollout](https://github.com/ElectronicBabylonianLiterature/ebl-api/pull/847)
adds public `GET /findspots/{findspot_id}/map-location`. The ID is the
canonical findspot record ID expressed as a nonnegative decimal integer in
the JavaScript safe integer range (0 to 9,007,199,254,740,991). A successful
response includes `findspotId`, `siteId`, `siteName`, `polygonIds`,
`locationPrecision`, `matchMethod`, `source`, `sourceRevision`, and nullable
`sector`, `area`, `building`, and `room`. The route serves the curated
location without tablet records or fragment counts. It returns HTTP 400
for an invalid ID, HTTP 404 for an unknown or unmapped findspot, and a
generic HTTP 500 for an unexpected storage or artifact failure.

## Findspot Query Filters

`GET /fragments/query` accepts a singular `findspotId` and comma-separated
`findspotIds`. When both are supplied, their IDs are unioned; other query
predicates and fragment authorization still apply. Duplicates are removed,
and pagination and document-total semantics are preserved.

IDs are non-negative decimal integers within the signed BSON 64-bit range.
Leading zeros and surrounding whitespace are accepted within the raw input
bounds. Empty, repeated, non-decimal, negative, oversized, or out-of-range
parameters return HTTP 422. The combined selection is limited to 200 distinct
IDs; the plural input is also limited to 200 entries. The
[parameter parser](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/common/query/parameter_parser.py)
defines the raw string bounds and validation messages, and the
[pattern matcher](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/fragmentarium/infrastructure/fragment_pattern_matcher.py)
define composition with the other predicates.

Follow the [mixed-version rollout rule](./04-lifecycle-and-compatibility.md#findspot-filter-rollout)
and [index preparation procedure](./05-operations.md#findspot-filter-index)
before enabling clients to send these filters.

## Caching

Some read endpoints use `ebl/cache/`. Chapter display responses are guarded
by shared revision and pending-write state plus an atomic content-revision
fence. See [Data Model — Caching](./02-data-model.md#caching) for the protocol
and [Operations](./05-operations.md#chapter-display-cache-deployment-and-recovery)
for activation and recovery requirements.

## Contract Change Rules

When adding, removing, or modifying an endpoint:

1. Update the affected resource and bootstrap together.
2. Update or add tests under `ebl/tests/<domain>/`.
3. Update [Authorization Coverage](#authorization-coverage) here when scopes
   change, and [Error Mapping](#error-mapping) when new exception types are
   introduced.
4. Follow [Lifecycle and Compatibility](./04-lifecycle-and-compatibility.md)
   for any breaking change.

## Related

- [Overview](./00-overview.md)
- [Architecture](./01-architecture.md)
- [Data Model](./02-data-model.md)
- [Lifecycle and Compatibility](./04-lifecycle-and-compatibility.md)
- [Contributing](./06-contributing.md)

## Last Reviewed

2026-12-22

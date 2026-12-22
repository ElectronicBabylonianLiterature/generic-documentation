# Architecture

Created: 2026-05-06
Last Reviewed: 2026-12-21

## Purpose

Describe the components of `ebl-api`, how they are wired together at startup,
and how a request travels through the system. Pointers are to concrete
modules in the
[ebl-api repository](https://github.com/ElectronicBabylonianLiterature/ebl-api/).

## Components

- **Falcon application** — the HTTP entrypoint, built in `ebl/app.py`.
- **Composition root** — `ebl/context.py` assembles the `Context` object that
  holds every service and repository the resources need.
- **Domain modules** — `ebl/<domain>/{web,application,domain,infrastructure}`.
  Each domain owns its routes, services, entities, and persistence adapters.
- **Auth backend** — `ebl/users/infrastructure/auth0.py` (`Auth0Backend`),
  merged with `NoneAuthBackend(Guest)` for unauthenticated access.
- **Error handler** — `ebl/error_handler.py` registers Falcon error handlers
  that map domain exceptions to HTTP status codes.
- **Cache layer** — `ebl/cache/` provides shared HTTP-cache support and
  domain-targeted helpers (for example chapter-level cache invalidation).
- **Changelog** — `ebl/changelog.py` records mutating operations on domain
  entities.
- **External integrations** — Auth0 (token verification + `userinfo`
  enrichment), Sentry (error reporting), the EBL AI service (annotation
  workflows), MongoDB + GridFS (persistence and media).

## Layering

Inside each domain, code is organized in four layers:

1. **Web** (`ebl/<domain>/web/`) — Falcon resource classes (`on_get`,
   `on_post`, ...) plus route registration in `bootstrap.py`. Parses route
   params, query strings, and bodies; enforces scope guards.
2. **Application** (`ebl/<domain>/application/`) — services that orchestrate
   use cases, plus Marshmallow schemas that load/dump domain objects across
   the API boundary.
3. **Domain** (`ebl/<domain>/domain/`) — entities, value objects, and
   invariants. No transport or persistence concerns.
4. **Infrastructure** (`ebl/<domain>/infrastructure/`) — MongoDB and GridFS
   adapters; query/aggregation pipelines; index management.

## Composition Root

`ebl/app.py` is the startup composition root. The sequence is:

1. Read environment variables.
2. Construct infrastructure clients (MongoDB connections, GridFS buckets,
   Auth0 backend, AI client, cache repository, ...).
3. Build the `Context` (`ebl/context.py`) holding all services and
   repositories.
4. Create the Falcon `App` and attach middleware:
   - Authentication middleware (Auth0 + guest fallback).
   - Cache middleware.
5. Register routes per domain by calling each domain's `create_*_routes`
   bootstrap.

## Route Bootstrap Map

Each domain registers its own routes:

| Domain | Bootstrap module |
|---|---|
| Signs | `ebl/signs/web/bootstrap.py` |
| Bibliography | `ebl/bibliography/web/bootstrap.py` |
| Corpus | `ebl/corpus/web/bootstrap.py` |
| Dictionary | `ebl/dictionary/web/bootstrap.py` |
| Files | `ebl/files/web/bootstrap.py` |
| Fragmentarium (Library) | `ebl/fragmentarium/web/bootstrap.py` |
| Lemmatization | `ebl/lemmatization/web/bootstrap.py` |
| Markup | `ebl/markup/web/bootstrap.py` |
| AfO Register | `ebl/afo_register/web/bootstrap.py` |
| Dossiers | `ebl/dossiers/web/bootstrap.py` |
| Provenance | `ebl/provenance/web/bootstrap.py` |

## Persistence

- Domain data lives in MongoDB collections owned by the matching domain's
  infrastructure module (for example
  `ebl/corpus/infrastructure/mongo_text_repository.py`,
  `ebl/fragmentarium/infrastructure/mongo_fragment_repository.py`).
- Binary media (photos, folios, public files) is stored in GridFS buckets,
  served through `ebl/files/web/files.py` and the fragment photo/folio
  resources.
- The `changelog` collection records mutations and is intentionally excluded
  from local DB-pull tooling (see `pull-db.sh`).

## Authentication and Authorization

- Tokens are RS256 JWTs verified by `Auth0Backend`. Required claims include
  `openid`; signature, expiration, and issued-at are checked.
- After verification, `Auth0User.get_scopes` merges scopes from both the
  `scope` claim (space-delimited string) and the `permissions` claim (array).
- Resource handlers enforce authorization via Falcon `before` hooks:
  - `require_scope(..., "<scope>")` for fixed scopes
    (for example `write:texts`, `write:bibliography`, `transliterate:fragments`,
    `lemmatize:fragments`, `annotate:fragments`, `create:proper_nouns`,
    `write:words`).
  - `require_fragment_read_scope` for dynamic per-fragment access.
  - `require_folio_scope` for `read:<folio>-folios` style permissions.
- Guest access uses `NoneAuthBackend(Guest)`.

The complete scope-to-route mapping is in
[API Contract](./03-api-contract.md#authorization-coverage).

## Request Lifecycle

A typical `POST /texts/{genre}/{category}/{index}/chapters/{stage}/{name}/lines`
request flows as follows:

1. Falcon routes the request to `LinesResource` (registered in
   `ebl/corpus/web/bootstrap.py`, defined in `ebl/corpus/web/lines.py`).
2. Auth middleware verifies the JWT and resolves user scopes.
3. The resource's `on_post` runs `require_scope(..., "write:texts")`.
4. The body is loaded by a Marshmallow schema in
   `ebl/corpus/web/chapter_schemas.py`/`ebl/corpus/application/schemas.py`.
5. The chapter ID is constructed from route parameters
   (`create_chapter_id`).
6. The `Corpus` service (`ebl/corpus/application/corpus.py`) runs the use
   case, invalidates the relevant `ChapterCache` entries, calls
   `MongoTextRepository`, and writes a `changelog` entry.
7. The result is dumped back to JSON via the API schema.
8. Any raised domain exception is caught by `ebl/error_handler.py` and
   mapped to its HTTP status (see
   [API Contract](./03-api-contract.md#error-mapping)).

## Read vs. Write Patterns

- **Write paths** typically: scope check → schema load → changelog entry
  → cache invalidation → repository update.
- **Read paths** typically: optional cache lookup → repository query (often
  via aggregation pipelines) → optional enrichment (dictionary, bibliography,
  media) → schema dump.

## Cross-Cutting Modules

- `ebl/common/query/` — shared query parsing
  (`parameter_parser.py`, `query_schemas.py`, `query_result.py`).
- `ebl/transliteration/` — line/token/text schemas and a
  `TransliterationQueryFactory` used by both Corpus and Fragmentarium for
  sign-based search.
- `ebl/alignment/`, `ebl/chronology/`, `ebl/io/` — supporting helpers for
  alignment logic, chronology, and import/integration flows.

## Positional transliteration search

[API #871](https://github.com/ElectronicBabylonianLiterature/ebl-api/pull/871) replaces sign matching for Library, Corpus, the chapter list and passage detail in one cutover. It preserves the HTTP fields, the ATF parser and sign standardization. The sign matcher uses positional matching in both the MongoDB and in-memory implementations. Remove `EBL_CANONICAL_SIGN_READS` only after the [coordinated cutover](./05-operations.md#deploy-positional-transliteration-search).

### Match rules

- A reading resolves through the sign list. A sign repeated on a single line counts once for a single-line search. Slash readings share one position, including when a second sign follows. The match for `kur ma` can therefore start at `kur/ma ma`.
- Search for a single reading or use a bracket choice. For example, `a e₂ mah ur`, `a kid mah ur` and `a [e₂|kid] mah ur` all match stored `a E₂/KID mah ur`. The literal query `a e₂/kid mah ur` has no match. A slash inside a compound grapheme retains its ATF meaning.
- `?` consumes one position and `*` consumes one or more positions. Both stay on their line. `[a|b c]` chooses between sequences of different lengths. Empty branches and nested choices are invalid.
- Recognized compound graphemes keep internal ATF flags. In `[ma |U.BA| ta]` the restored signs form a sequence. For compatibility, `[ma |ti| ta]` with a plain reading between two nonempty branches remains a three-way choice. Supply one transliteration parameter per request.
- The [query factory](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/eb6d2ecd96523214c8036a2e0a42541295ebf070/ebl/transliteration/application/transliteration_query_factory.py) limits each query to 4,096 UTF-8 bytes, 32 nonblank lines and 128 compiled steps. Each choice counts its opening, branch separators and closing as steps in addition to the steps in every branch.
- Multiple query lines must match consecutive sign lines in one stream. Summary counts include every overlapping start. Detail views show the union of matching lines. For example, matches on lines 1–2 and 2–3 contribute two starts and display lines 1, 2 and 3 once each. Corpus deduplicates matching line and variant pairs across manuscripts.
- `/corpus/query` reports complete windows of literary lines and variants. `/textsearch` can also display colophons. Neither counts a match that needs an unplaced line, which has no result field. Repeated manuscript entries keep separate source positions until results are mapped back to literary lines.
- Library version 2 stores distinct codes and corresponding zero-based sign-line numbers in `_canonicalSigns`. The current text supplies the positions of structural markers. The index narrows candidates using unconditional terms. Single signs use exact stored line numbers after a byte comparison to distinguish equal collation keys. Multi-sign searches check positions within candidates.
- Library reads fragment scopes and search snapshots from the primary. With no safe term, no compatible index or no verified guard, the same sign semantics operate directly on the source stream. This can require a scan. Connection failures still propagate. Corpus uses the positional matcher per manuscript and has no persistent line index in this release.

### Query preparation and exact results

The Library and Corpus query factories resolve plain lowercase readings and numeric subscripts in one sign-list lookup per request. Only unique, non-splittable readings can bypass ATF parsing. All other literals use the parser, including slash and compound forms. The lookup sees edits and imports on the next request. Changing the standardization of a sign still requires regenerating affected source sign streams.

Use the [sign-list inspection and repair procedure](./05-operations.md#rebuild-search-streams-after-a-sign-list-change) during a coordinated sign import. Check both collections before reopening. The canonical backfill alone cannot detect an obsolete reading in the source stream.

Library checks the caller's current scopes again before returning previews. Paginated MongoDB searches also compare the sign stream and line layout fingerprints, including lemma positions when relevant. A missing, inaccessible or changed item triggers a fresh selection with a single retry. Repeated conflicts fail closed. These checks cover selected rows and do not provide transactional isolation across pages. Combined queries require both criteria in the document and count the union of matching lines or line/variant pairs. Single-lemma AND queries avoid constructing a full vocabulary.

Library prepares normalized preview lines on first use. Each repository keeps up to 32 MiB of serialized line data in memory, keyed by a SHA-256 digest of the complete source line. A new process starts empty. No preview collection or migration is needed. The current result supplies the location, index, parser version, metadata, photo, matching lines and counts. A line edit produces a new key even when the canonical signs stay the same.

### Optional in-memory positional index

Set `EBL_SEARCH_SNAPSHOTS=1` on an isolated worker to evaluate the additional index. It is off by default. The Waitress application factory starts background builds for both Library and Corpus at worker startup. Importers and maintenance scripts that only create a context do not start these builds. Requests use MongoDB while their index is being built. Failed builds can retry on an eligible search after 30 seconds. Allow memory per worker for both indexes and the temporary cost of rebuilding them.

- The worker needs primary reads on a replica set, majority reads, and permission to watch each source collection. The build opens a change stream before scanning. The worker checks primary identity, majority progress and the stream before and after each indexed query. Each worker maintains its own stream and immutable index. Never copy a warmed index into another process.
- On the next eligible search, each worker rereads up to 16 changed IDs per batch and verifies the change stream again before publication. Inserts, deletes, line edits and changes in guest visibility update the affected entries. Library applies the guest filter again and restores the correct page order. For chapter insertions, MongoDB also sorts chapter metadata and returns the ordered IDs to preserve language-aware ordering. Unrelated description edits leave the index in place.
- Whole-document replacements, changes to sort fields, excessive churn and accumulated patch limits trigger a background rebuild. Each worker limits retained changes to a quarter of the original document count, with a minimum of 16 and maximum of 256. Concurrent requests can share a validation that began after they arrived. Waiting over 10 ms for the state lock or 100 ms for a validation triggers fallback to MongoDB. These limits do not bound database calls.
- For a warm cutover, wait for the worker log to show `Prepared positional index` for both collections before routing traffic. Startup does not block readiness. Preview lines are still prepared on demand. To populate the bounded preview cache, run common Library searches on each worker. Measure process RSS, p50, p95 and p99 with concurrent readers and edits, including fallback requests. Keep the flag off if worker memory or fallback load exceeds the deployment budget.
- Only paginated exact transliteration searches qualify. Guest Library pages recheck access during hydration. Scoped Library searches, combined lemma or metadata filters, complex canonical terms with embedded delimiters and page-only counts continue through MongoDB. The guarded Library pipeline uses first-line postings for eligible multi-sign queries and verifies each complete window.
- Both paths preserve the API fields and exact total counts. Unset the variable and restart workers to disable the memory indexes independently of the [storage migration](./05-operations.md#deploy-positional-transliteration-search).

### Comparing the production compiler and lexicon experiments

The [opt-in benchmark](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/eb6d2ecd96523214c8036a2e0a42541295ebf070/ebl/tests/transliteration/benchmark_lexicon.py) compares the parser, the production per-request lookup, a fixed sign cache and a precompiled experimental lexicon. Leave `EBL_SEARCH_SNAPSHOTS` unset to measure the MongoDB path. Record the sign indexes printed by the benchmark and compare them with the deployment. Set `LEXICON_CREATE_INDEX=1` for a separate run with the compound reading index on the disposable database.

Use the project's isolated pytest MongoDB setup, with no development or production connection. Run the benchmark serially from the `ebl-api` repository root.

```sh
python -m pytest -q -s ebl/tests/transliteration/benchmark_lexicon.py
```

Set `LEXICON_ROUNDS=0` for the correctness pass alone. The default adds five measured rounds after warm-up. Each round runs 31 inputs on both routes with each compiler. Each version must agree on full responses and independently enumerated totals. The fixtures include 1,536 fragments, 81 restricted records and 96 chapters with two manuscripts each. The benchmark reports p50 and nearest-rank p95 separately for wildcard-only inputs and other queries. The timing includes API serialization and excludes startup, browser rendering and network latency. Increase the number of rounds for tail latency comparisons and repeat with representative data before drawing deployment conclusions.

## Related

- [Overview](./00-overview.md)
- [Data Model](./02-data-model.md)
- [API Contract](./03-api-contract.md)
- [Operations](./05-operations.md)
- [Contributing](./06-contributing.md)

## Last Reviewed

2026-12-21

# Operations

Created: 2026-05-06
Last Reviewed: 2026-12-22

## Purpose

Operational reference for running, deploying, monitoring, and recovering
`ebl-api`. All paths are relative to the
[ebl-api repository](https://github.com/ElectronicBabylonianLiterature/ebl-api/).

## Build and Runtime Artifacts

| Artifact | Purpose |
|---|---|
| `Dockerfile` | Production image build for the API service. |
| `docker-compose.yml` | Full local stack (API + MongoDB + supporting services). |
| `docker-compose-api-only.yml` | API-only compose target for lightweight runs. |
| `docker-compose-updater.yml` | Compose target for the data updater workload. |
| `Taskfile.dist.yml` | Canonical command surface (`task ...`) for build, lint, type-check, test, run. |
| `pyproject.toml` | Poetry project definition and dependency pins. |
| `poetry.toml` | Poetry environment configuration. |
| `pull-db.sh` | Local database pull helper; intentionally excludes the `changelog` collection. |

## Environments and Configuration

The service is configured by environment variables read at startup in
`ebl/app.py`. Required values (see
[`ebl-api/README.md`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/README.md#environment-variables)
for the authoritative list):

```dotenv
AUTH0_AUDIENCE=<Identifier from Auth0 API Settings>
AUTH0_ISSUER=<Domain from Auth0 Application Settings, or custom domain>
AUTH0_PEM=<Signing Certificate (PEM) from Auth0 Application Advanced Settings, base64-encoded>
MONGODB_URI=<MongoDB connection URI, may include database>
MONGODB_DB=<optional database name, defaults to the database in MONGODB_URI>
EBL_AI_API=<AI API URL; use a safe dummy value if not needed>
SENTRY_DSN=<Sentry DSN>
SENTRY_ENVIRONMENT=<development|production>
CACHE_CONFIG=<Falcon-Caching configuration JSON; optional, Null backend by default>
```

Operational categories that matter most:

- **Auth0** — issuer, audience, base64-encoded signing certificate.
  Misconfiguration shows up as 401/403 spikes. The backend reads scopes
  from both the `scope` claim and the `permissions` claim and merges
  them; a legacy Auth0 Rule used to copy permissions into `scope` and is
  no longer required, but the upstream README keeps the example for
  reference. Auth0 user metadata supplies the `eblName` field via a Rule
  / Action.
- **MongoDB** — connection string and credentials. Drives nearly every
  request.
- **Sentry** — DSN for error reporting.
- **EBL AI service** — endpoint and credentials for annotation workflows.
- **Cache** — `CACHE_CONFIG` JSON (for example
  `{"CACHE_TYPE": "simple"}`) selects the
  [Falcon-Caching](https://falcon-caching.readthedocs.io/) backend.

Poetry does not read `.env` files. Export variables in the shell, run via
`task` (which loads them), or use a helper such as
[`direnv`](https://direnv.net/) or
[`Set-PsEnv`](https://github.com/rajivharris/Set-PsEnv).

Validate `.env` (or the equivalent secret store entries) before any
deployment; missing values are the most common cause of local startup
failures.

### Caching Usage in Code

Falcon-Caching is wired into resources via two patterns documented in the
upstream README:

```python
@cache.cached(timeout=DEFAULT_TIMEOUT)
def on_get(self, req, resp):
    resp.text = ...  # `text`, not `media`: v1.0.1 does not cache `media`
```

```python
@cache_control(["public", "max-age=600"])
def on_get(self, req, resp):
    ...
```

A predicate may be passed to `cache_control` to control conditional
headers (for example, only add the header for unauthenticated requests).

### Docker Compose: MongoDB User Bootstrap

When bringing up the full stack via `docker-compose up`, create
`./docker-entrypoint-initdb.d/create-users.js` **before** the database is
started for the first time:

```javascript
db.createUser({
  user: "ebl-api",
  pwd: "<password>",
  roles: [{ role: "readWrite", db: "ebl" }],
});
```

In addition to the variables above, compose-based runs need:

```dotenv
MONGODB_URI=mongodb://ebl-api:<password>@mongo:27017/ebl
MONGO_INITDB_ROOT_USERNAME=<Mongo root user>
MONGO_INITDB_ROOT_PASSWORD=<Mongo root user password>
MONGOEXPRESS_LOGIN=<Mongo Express login username>
MONGOEXPRESS_PASSWORD=<Mongo Express login password>
```

## CI

GitHub Actions workflows live under `.github/workflows/`:

- `main.yml` — primary build/test pipeline run on pushes and pull requests.
- `codeql.yml` — security analysis.
- `secret-scan.yml` — GitGuardian secret scanning.

Required build, test, quality, and security checks must pass before merge.
CI uses a local single-node MongoDB replica set. Media integration tests cover
transactions, source collisions, atomic swaps, failed batches, concurrent
promotions, typed identities, stale deletion completion, protected legacy
bytes, forged handles, interrupted writes, and binary validation. Locally,
media tests reuse a replica-set test client or start a temporary instance with
`pymongo-inmemory`; unique test databases are removed after use and production
connection settings are unnecessary.

## Deployment

- Images are built from the repository `Dockerfile`.
- Deployments are versioned via the standard release flow for the
  ElectronicBabylonianLiterature org. Roll-forward and roll-back are at the
  container/image level.
- A deployment is considered healthy when the standard read paths
  (`/statistics`, `/fragments`, `/texts`, `/words`, `/signs`) return 2xx
  with baseline latency.

## Chapter Display Cache Deployment and Recovery

Before activation, API maintainers and the database operator must confirm the
production read preference, inventory all API replicas and batch workers, and
approve a deployment window that permits the quiescent procedure below.
Chapter caching requires primary reads; other read preferences bypass caching
and emit a warning when the cache-state repository is initialized.

The [cache protocol](./02-data-model.md#caching) describes lease expiry and
revision fencing during normal operation.

Old workers do not participate in this protocol. Mixed old/new workers are
unsafe during deployment or rollback; this is separate from normal operation,
where expired writer leases recover automatically. Before first activation,
after rollback, or after any overlap with old writers:

1. Stop **all** old and new chapter readers, writers, and batch jobs, and wait
   for every in-flight request and job to finish.
2. With workers still stopped, run the cleanup against an explicitly selected
   endpoint and database:

   ```sh
   poetry run python -m ebl.cache.clear_versioned_chapter_cache \
     --uri-env CACHE_RECOVERY_URI --database DATABASE --confirm-quiescent
   ```

3. Start only workers implementing the shared cache protocol.

The command deletes only private `chapter-display-v2:` payloads and normally
preserves chapter revision/pending metadata. Add `--repair-pending` only while
quiescent to clear abandoned counters, including pre-lease legacy state. Repair
rotates the epoch and increments the revision. Never run recovery while any
reader or writer remains active; a request could otherwise repopulate a cache
after cleanup. The command is not part of ordinary request handling.

Source: [`clear_versioned_chapter_cache.py`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/cache/clear_versioned_chapter_cache.py).

## Media Index Preparation and Rollout

Media writes require the [transactional topology](./02-data-model.md#transaction-and-read-requirements).
Imports, startup and media reads do not prepare media storage indexes or
run a backfill. API #869 does [create annotation indexes at startup](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/web/bootstrap.py#L63-L67),
even with the media API disabled. Resolve duplicate photo bindings before
starting the first instance.
Before the first write, initialize both sets of indexes in an authorized
maintenance process for the intended database.

```python
from ebl.media.infrastructure.grid_fs_media_representation_store import (
    GridFsMediaRepresentationStore,
)
from ebl.media.infrastructure.mongo_media_repository import MongoMediaRepository

repository = MongoMediaRepository(database)
store = GridFsMediaRepresentationStore(database)
repository.assert_writable_topology()
repository.create_indexes()
store.create_indexes()
```

Preparation validates existing media/source-reservation consistency first.
It derives each canonical source key from the stored import source, rejects
missing or mismatched keys, and verifies every reservation owner. Resolve
any inconsistencies before retrying.
Preparation does not import originals or create gallery records. See the
[shared collection/index definitions](./02-data-model.md#media-collections-and-indexes).

The [backfill command](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/io/media/backfill.py)
provides `dry-run`, `prepare-indexes` and `apply`. Select the environment and
database explicitly. A dry run neither creates indexes nor writes data.
Write phases require matching `--confirm-database`. For `apply`, pause source
writes and pass `--confirm-source-writes-paused`. Keep the staging journal.
Measure throughput with bounded batches since writers share a transaction lock.

Protect legacy originals and adopted file IDs while resolving sources.
Generate owned previews because legacy generators can clear thumbnails.
Direct database or maintenance operations can still delete legacy bytes.

### Version and database selection

Deploy the compatible backend first. Run and verify migration before enabling
the gallery. Set `MEDIA_API_ENABLED=true` and restart to register media routes.
The default is `false`. On API master legacy routes remain available in either
mode. See the [media API contract](./03-api-contract.md#media-reads).

The following procedures target [API #869](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/app.py#L134-L138).
Its [legacy routes](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/web/bootstrap.py)
default to `LEGACY_PHOTOS_ENABLED=false`. Enabling them without the media API
prevents startup. With both enabled, legacy reads check item access and
retired copies. Keep the media API enabled for [frontend #894](https://github.com/ElectronicBabylonianLiterature/ebl-frontend/pull/894),
which uses authorized media and ignores `hasPhoto`.

Use the matching checkout and locked Poetry environment on Linux. The API
runtime image omits offline tools. Supply `MONGODB_URI` through the usual
secret mechanism with the existing fragments database in the URI. Set `DB`
to that exact name. If `MONGODB_DB` is set, it must also match both names.
Stop on any mismatch. The [API](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/app.py#L93)
honors the override, [backfill](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/io/media/backfill.py#L129)
selects `--database` directly and both repair scripts check the URI database.

### Institutional uploads

Pair the updated backend with the [data preparation uploader](https://github.com/ElectronicBabylonianLiterature/ebl-api-data-preparation/pull/20).
Link displays to the stored original's checksum. Include older staged
displays in the migration inventory. Load the fragments collection first.
Before validation or upload, provision
the media indexes on a writable replica set, including `media_file_owner`
on `handle.mediaId` and `deleted`. This command skips legacy bucket indexes.

```sh
poetry run python -m ebl.io.media.backfill prepare-indexes --owned-only \
  --database "$DB" --confirm-database "$DB" --uri-env MONGODB_URI
```

Every manifest PHOTO must have a single frame and valid EXIF orientation.
Missing orientation defaults to upright. An invalid photo blocks the entire
batch before staging.

The worker commits the original before building native tiles for eligible
JPEGs above 40 MP. Grant access to `mediaTiles`, install a supported
libjpeg-turbo `djpeg` and reserve private scratch space for the source plus
three bytes per pixel per worker. Use `--photo-workers 1` to limit parallelism.

- Native sources are limited to 512 million pixels and 512 MiB. Retrying an
  `unsupported` original cannot enable zoom. A dimension mismatch hides the
  tile set until explicit repair.
- [ICC checks](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/media/infrastructure/tile_profile.py)
  before the first JPEG scan verify segment completeness, declared length,
  signature and tag ranges. Tagged sources need three components and an RGB
  profile LittleCMS can transform to sRGB. Tiles retain the profile. These
  checks cannot certify every tag or color accuracy.
- Invalid or incompatible profiles (`InvalidTileProfileError`) and profiles
  over 1 MiB (`UnsupportedTileSourceError`) stop automatic retries and require
  operator review. Above 14 MiB the builder progressively shrinks the upright
  JPEG overview at fixed quality and color sampling. Original and native tile
  dimensions stay unchanged.

A pending result preserves the upload. Retry with the same verified receipt.
Automatic retries verify published generations and leave incomplete or corrupt
sets for review. If pending persists, confirm no worker is using that photo.
Use the receipt's `stored._id` for [targeted repair](#native-tiles-and-thumbnail-repair).
Keep reconciliation and manual maintenance separate from active uploads.
Repeat the upload after repair to update the receipt.

### Prepare owned photographs before enabling Tag Signs

Follow the [cutover and rollback procedure](./04-lifecycle-and-compatibility.md#media-compatibility).
Rehearse on an isolated replica set with a recoverable snapshot of the media
registry, originals, derived files, fragments, annotation sets and history.
Stop older annotation writers and crop jobs through cutover.

Verify the media indexes and repository write lock. Use `--all-photos` in
place of `--media-id "$ID"` for an inventory. Record per-ID results and exit
status. Both scripts continue after individual failures. Exit status 1 can
mean some IDs were already published. Check active and staged handles before
retrying failed IDs. Set `ID` to a reviewed active PHOTO identifier. For each
[original migration](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/scripts/migrate_media_originals.py#L51),
review the dry run and capacity before applying one ID at a time.

```sh
poetry run python -m scripts.migrate_media_originals \
  --database "$DB" --media-id "$ID"
poetry run python -m scripts.migrate_media_originals \
  --database "$DB" --media-id "$ID" --apply
```

Recover missing bytes from the archive. For a single borrowed original add
`--source-file PATH` to both commands to verify an independently recovered
exact file. Never reconstruct an original from a preview. Migration checks
the original and reads staged bytes back before switching references. It
retains previous files. Rerun after interruption or an uncertain transaction
result. Inspect active handles and staged records before separate cleanup.

For photos up to 40 MP, rerun migration even on owned originals to repair
missing or corrupt small thumbnails. It creates an upright JPEG with a
maximum edge of 240 pixels and preserves other sizes. Originals in this
range over 128 MiB can be archived but migration reports
`Tag Signs unavailable` even on dry runs.

### Native tiles and thumbnail repair

For eligible JPEGs above 40 MP, use the decoder and private scratch space
described under [institutional uploads](#institutional-uploads). Repair old
sets missing an integrity manifest. Run the [tile builder](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/scripts/build_media_tiles.py#L58)
offline with the reviewed ID and inspect the dry run before applying.

```sh
poetry run python -m scripts.build_media_tiles \
  --database "$DB" --media-id "$ID"
poetry run python -m scripts.build_media_tiles \
  --database "$DB" --media-id "$ID" --apply
```

Use `--all-large` instead of `--media-id "$ID"` to scan active large JPEGs.
Run `--reconcile` separately to count abandoned tile generations. Stop tile
writers and review the dry run before using `--reconcile --apply`, which
[deletes those generations](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/media/infrastructure/tile_publication.py#L153-L177).

Tile preparation creates a missing small JPEG from the upright overview
with a maximum edge of 240 pixels. A verified upload retry or targeted
`--apply` can restore thumbnails without replacing published native tiles.
For missing or corrupt bytes behind a stored handle, use the offline command.
It verifies the overview and replaces the handle only if representations
still match. Replacement requires media indexes, a writable replica set and
permission to write owned representations.

After either repair, reconcile existing upload receipts with active handles
before retrying uploads. Check [thumbnail selection](./03-api-contract.md#media-reads)
on search results with and without a preview on the primary item.

Start the new API with `MEDIA_API_ENABLED=true`. Complete the
[cutover checks](./04-lifecycle-and-compatibility.md#tag-signs-cutover)
and historical review before admitting edits with the matching frontend.

### Review a historical annotation set

1. Preserve an immutable snapshot of the exact BSON document and prior
   crops. Establish the typed original file ID and SHA-256 independently
   from a trusted archive tied to that set. A filename, single photo,
   dimensions or primary flag cannot establish provenance.
2. Compare every box and token path with the archive, authorized original
   and current text. Confirm upright full-frame percentages without
   transformations. Leave missing originals, multiple candidate sets or
   insufficient evidence unresolved. Keep all 181 VAT.269 boxes blocked
   until each has been reviewed.
3. In a trusted offline curator process, construct `HistoricalReview` with
   the archive reference, typed file ID, original digest, SHA-256 of the
   original BSON including its ID, SHA-256 of the reviewed UTF-8 ATF, exact
   reviewed count and `upright-percent-v1`. Record the reviewer and immutable
   evidence outside the application. Never accept this attestation from a
   web client or infer it from the gallery.
4. For duplicate token links, supply only independently verified corrections
   in `HistoricalReview.path_corrections`. For example,
   `PathCorrection("box-17", (0, 0, 0), (0, 0, 2), "nu", "NU")` identifies
   the box, archived duplicate path, reviewed path, value and sign name.
   The default `kind` is `HasSign`. The service checks the reading against
   the text, preserves IDs and geometry and records the correction with the
   archive digest. Block the set unless every linked box has a unique reading.
5. Call `context.get_annotations_service().bind_reviewed(target, user, review)`
   for that single binding. The [service](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/application/annotations_service.py)
   validates provenance and versions, regenerates all crops and publishes the
   audited binding atomically. Verify the result and changelog before editing.
   Retain old crops and the archive. Reread after failure or an uncertain result.

Review sets exceeding the box count or individual crop limit separately.
An archived empty set with the same evidence can be verified with count
zero so other photographs can be annotated.

### Review paths after a transliteration change

Keep the editor closed while a curator compares the archived set with the
current edition and verifies every updated path and reading. Offline,
construct `TextReview` with the archive reference, current annotation revision,
previous text digest from the set and reviewed text digest from the fragment.

Call `service.review_edition(target, user, review, entries)` with the original
photo binding and complete reviewed box list. This preserves unchanged crops
and records the review with the new revision. Repeat review if the edition
or annotation set changes before publication.

### Crop regeneration and training export

Install Little CMS 2 development headers before building Pillow from source.
Run `poetry run python -m scripts.verify_pillow_codecs` to verify support.
New sign crops, training PNGs and generated JPEG previews use sRGB for
supported embedded profiles. CMYK originals convert to RGB. Regenerate
existing crops to apply the correction.

With the media API enabled, call
[`migrate_cropped_images.regenerate_images`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/migrate_cropped_images.py)
with the application context, authenticated curator, explicit
`AnnotationTarget` and current set revision. Bulk deletion is disabled.
Regeneration and historical binding stage batches in private temporary
space for encoded crops. Reserve transaction capacity for the entire set.
One revision-checked transaction publishes it. A failed batch leaves the
previous revision intact.

Detection checks boxes against upright native dimensions. See
[editing and save limits](./03-api-contract.md#editing-and-save-limits)
for interactive crop budgets, batching and retry behavior.

The [offline training export](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/retrieve_annotations.py)
requires the media API and verified public originals up to 40 MP and 128 MiB.
Use fresh empty image and annotation directories for every run. Supply
both `-oi` and `-oa` or neither. Add `-c` for classification.

```sh
poetry run python -m ebl.fragmentarium.retrieve_annotations -f finished
```

- `-f finished` or `-f selected` includes the corresponding list from
  `ebl/fragmentarium/annotations.json`. A missing list is an error. Empty
  inclusion lists and lists without matches export no sets.
- `-f unfinished` excludes the finished list. Omit `-f` for all nonempty sets.
  Only selected nonempty sets undergo binding checks. Any unresolved set
  in that selection stops export.

Keep the separate manifest of media and annotation revisions from each
successful run. Isolate incomplete runs and use fresh directories after
any failure.

### Media Failure Recovery and Deletion

A failed or interrupted owned upload has a registry entry with `ready=false`.
It is never readable. An exception during writing deletes only that upload's
owned file and marks its registry entry deleted. A process crash can leave
pending entries for a later explicit recovery command to inspect.

Retain an adopted registration when metadata creation fails, so retrying the
same audited source reuses the protected handle. Do not apply generic binary
cleanup to borrowed handles on a failed import. Generated previews may be
cleaned up by their exact owned handles.

Replacement returns superseded handles without deleting their bytes. Physical
cleanup must wait until readers holding those handles have finished; the store
does not coordinate active streams. The read-only media HTTP API
exposes no replacement or deletion routes, and the migration preserves existing
records.

Metadata deletion first hides the media and reserves its import source.
The returned `StoredMedia.deletion_token` identifies that exact deletion
generation. Pass the returned object unchanged to `finish_delete` after binary
cleanup. An old completion cannot remove a later identical deletion generation.

## Findspot Filter Index

The database operator must prebuild the `fragments` index
`{archaeology.findspotId: 1}` before deploying, or approve a startup build window.
Otherwise, application startup builds the index and waits for it to finish.
The declaration lives in
[`MongoFragmentRepository`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/fragmentarium/infrastructure/mongo_fragment_repository.py).
Coordinate the build against the intended database and collection before
restarting serving replicas. Complete the
[all-replicas compatibility rollout](./04-lifecycle-and-compatibility.md#findspot-filter-rollout)
before enabling filter-dependent clients.

## Reliability Baseline (SLO / SLI)

Initial targets to refine with production telemetry:

### Service Level Indicators

- **Availability** — successful requests / total requests for public API
  endpoints.
- **Latency** — p95 duration per endpoint family (read vs. write).
- **Error rate** — 5xx responses / total requests.

### Service Level Objectives

| SLO | Target |
|---|---|
| Monthly availability | ≥ 99.9% successful request ratio |
| Read latency (p95) | < 500 ms on `/fragments`, `/texts`, `/words`, `/signs` |
| Write latency (p95) | < 1200 ms on guarded write paths |
| Error budget | 5xx ratio < 0.1% monthly |

### Alert Thresholds

| Signal | Warning | Critical |
|---|---|---|
| Availability | < 99.8% over rolling 30 min | < 99.5% over rolling 15 min |
| Read p95 latency | > 700 ms for 30 min | > 1000 ms for 15 min |
| 5xx error ratio | > 0.5% for 20 min | > 1% for 10 min |

The service owner reviews SLOs monthly and after major architecture, index,
or query changes; post-incident findings should feed back into these
thresholds.

## Incident Response

### Severity

- **SEV-1** — full outage, auth broken for all users, or data-corruption
  risk.
- **SEV-2** — critical feature unavailable or severe latency/error spike.
- **SEV-3** — partial degradation with workaround.

### Detection signals

- Elevated 5xx rate.
- Spikes in 422/409 (client-impacting workflow regressions).
- Spikes in 401/403 (auth misconfiguration).
- MongoDB connectivity or timeout errors.

### Response

1. **Confirm scope** — reproduce against a known endpoint
   (`/statistics`, `/fragments`, `/texts`); review recent deploys and
   config changes.
2. **Stabilize** — roll back the latest deployment if a regression is
   confirmed; selectively disable non-critical write paths while keeping
   read access alive if needed.
3. **Triage** — verify Auth0, MongoDB, Sentry, and EBL AI environment
   variables; check token verification path; inspect recent changes in the
   relevant `bootstrap.py` and schema modules; review Sentry events.
4. **Validate recovery** — targeted health checks on top endpoints, run a
   relevant test subset, confirm 5xx rate has returned to baseline.
5. **Post-incident** — publish an incident report with timeline, root cause,
   and preventive actions; add regression tests for the failed path; update
   this doc and runbooks if process changes are required.

## Backup and Restore

Scope:

- Domain collections used by corpus, fragmentarium, dictionary, bibliography,
  dossiers, and adjacent modules.
- GridFS buckets where applicable (`photos`, `folios`, public files).
- The `changelog` collection is intentionally excluded from local migration
  tooling (see `pull-db.sh`); operational backups should still cover it.

Strategy:

1. Logical backups via authenticated `mongodump` covering required
   collections and GridFS buckets.
2. Production: daily full backup plus a snapshot before every major
   migration. Staging: at least weekly, and before schema/index migrations.
3. Restore to an isolated environment first; validate document counts on key
   collections, index presence on hot collections, and run smoke checks
   against `/fragments`, `/texts`, `/signs`, `/bibliography` before any
   production cutover.
4. Cutovers happen in a maintenance window with read/write impact
   communicated up front.

### Per-Collection Snapshot Before a Migration

For targeted work (notably reshaping a field on `fragments`) it is
sufficient — and faster than a full backup — to duplicate the affected
collection in place. The naming convention is
`<source-collection-name>_backup_<yyyy-mm-dd>`. Two equivalent options:

1. In Studio 3T (or any equivalent GUI), right-click the collection and
   choose **Duplicate Collection**, then set the name as above.
2. From `mongosh` or VS Code's Mongo extension:

   ```js
   use("ebldev");

   const today = new Date().toISOString().slice(0, 10);
   db.getCollection("fragments").aggregate([
     { $out: `fragments_backup_${today}` },
   ]);
   ```

Use production credentials and the production DB name when the target is
production. Keep the backup until the migration has been validated end
to end.

Integrity checks after restore:

- Verify reference linking (fragment references, chapter text links).
- Validate media retrieval if GridFS data is included.
- Verify scope-gated endpoints with representative users.

## Data Update Scripts

Schema and parser changes can leave existing documents stale. The
upstream codebase ships maintenance entry points for the affected
domains. Each can be run locally (`poetry run python -m <module>`),
in a standalone container, or via the dedicated compose target.

| Module | Purpose | Side effects |
|---|---|---|
| `ebl.fragmentarium.update_fragments` | Re-derive transliteration + signs for all fragments. | Writes `invalid_fragments.tsv`. |
| `ebl.corpus.update_texts` | Resave Corpus texts under the latest schema. | Writes `invalid_texts.tsv`. Does **not** reparse transliterations. |
| `ebl.alignment.align_fragmentarium` | Align all Fragmentarium fragments against the Corpus. | Writes results to the path passed via `-o`. |

The legacy `ebl.fragmentarium.migrate_cropped_images` command rewrites the
cropped image bucket to remove orphaned duplicates. Keep it stopped during
cutover. API #869 disables bulk cleanup. Use [curator regeneration](#crop-regeneration-and-training-export)
for a single verified binding.

`align_fragmentarium` accepts:

```text
-h, --help                     show this help message and exit
-s SKIP, --skip SKIP           Number of fragments to skip.
-l LIMIT, --limit LIMIT        Number of fragments to align.
--minScore MIN_SCORE           Minimum score to show in the results.
--maxLines MAX_LINES           Maximum size of fragment to align.
-o OUTPUT, --output OUTPUT     Filename for saving the results.
-w WORKERS, --workers WORKERS  Number of parallel workers.
-t, --threads                  Use threads instead of processes for workers.
```

### Production Database Update Procedure

Follow these steps in order; do **not** start the migration before the
new deployment is confirmed live.

1. Implement the new functionality.
2. Implement fallback logic to handle old data if the new model is
   incompatible.
3. Verify on the development database that fragments update correctly.
4. Deploy to production.
5. Run the migration script.
6. Fix invalid fragments listed in the `*.tsv` output.
7. Remove the fallback logic.
8. Deploy to production.

### `pull-db.sh`

Use a fresh private dump directory and a disposable target database.
`mongorestore --drop` replaces each collection it restores. Old dumps can
reintroduce collections skipped by the current dump, including `changelog`.

The [API #869 helper](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/pull-db.sh#L35-L72)
excludes legacy photos, thumbnails, folios and tiles. Set
`PULL_DB_INCLUDE_MEDIA=true` only for an authorized transfer of
`media.files`, `media.chunks` and `cropped_sign_images`. Excluded
collections already on the target remain in place.

Configure the source defaults in the environment.

```dotenv
PULL_DB_DEFAULT_SOURCE_HOST=<source MongoDB host>
PULL_DB_DEFAULT_SOURCE_USER=<source MongoDB user>
PULL_DB_DEFAULT_SOURCE_PASSWORD=<source MongoDB password>
```

### ATF Importer

The ATF importer converts external `.atf` files (Oracc, c-ATF) to the
eBL-ATF flavor. Command-line surface and troubleshooting steps are
documented in
[`tools/atf-importer-runner/README.md`](../tools/atf-importer-runner/README.md)
and in the upstream
[`ebl-api/README.md`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/README.md#importing-atf-files).
The eBL-ATF grammar itself lives at
[`ebl-api/docs/ebl-atf.md`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/docs/ebl-atf.md).

## Operational Snippets

Short scripts kept on hand for one-off maintenance. Run them against a
recent backup first; both touch the `fragments` collection directly.

### Remove duplicate folios

Deduplicates folios within each fragment by `(number, name)`.

```js
db.getCollection("fragments")
  .find({ "folios.0": { $exists: true } })
  .forEach(({ _id, folios }) => {
    const newFolios = folios.filter(
      (folio, index, self) =>
        self.findIndex(
          (folio2) =>
            folio2.number === folio.number && folio2.name === folio.name,
        ) === index,
    );
    db.getCollection("fragments").update(
      { _id },
      { $set: { folios: newFolios } },
    );
  });
```

### Find fragments in a collection without photos

Returns the IDs of fragments in the given collection that have neither a
photo in the `photos` GridFS bucket nor a join under the `joins`
collection.

```js
var fragments = db.fragments
  .find({ collection: "Kuyunjik" }, { museumNumber: 1 })
  .toArray();

var idsWithoutImageMatch = [];

fragments.forEach(function (fragment) {
  var joinedFragments = db.joins
    .find({ "fragments.museumNumber": fragment.museumNumber })
    .toArray();

  if (joinedFragments.length === 0) {
    var imageExists =
      db.photos.files.countDocuments({ filename: fragment._id + ".jpg" }) > 0;
    if (!imageExists) {
      idsWithoutImageMatch.push(fragment._id);
    }
  }
});

idsWithoutImageMatch;
```

### Attach folios to fragments in bulk

Given a list of `(name, number, _id/accession)` tuples, attach each
folio entry to its fragment and return the list of fragments that
could not be found. Adapt `name` and the list as needed.

```js
function attachFolios() {
  const folios = [
    { number: "001", accession: "", _id: "BM.45657" },
    { number: "002", accession: "", _id: "BM.45727" },
    // ...
  ];
  const missing = [];
  folios.forEach(({ number, _id, accession }) => {
    const query = accession !== "" ? { accession } : { _id };
    if (db.getCollection("fragments").findOne(query)) {
      db.getCollection("fragments").updateOne(query, {
        $addToSet: { folios: { name: "WMR", number } },
      });
    } else {
      missing.push({ number, accession, _id });
    }
  });
  return missing;
}
attachFolios();
```

After a bulk folio import, prepend a record entry describing the
provenance of the change so it shows up in the fragment’s history:

```js
db.getCollection("fragments").updateMany(
  { "folios.name": "WMR" },
  {
    $push: {
      record: {
        $each: [
          {
            user: "Mayer",
            type: "HistoricalTransliteration",
            date: "1970-01-01/2018-12-31",
          },
        ],
        $position: 0,
      },
    },
  },
);
```

## Troubleshooting

| Symptom | Likely cause | First checks | Remediation |
|---|---|---|---|
| 401/403 spikes | Auth0 misconfiguration or missing scopes | `AUTH0_AUDIENCE`, `AUTH0_ISSUER`, token claims | Correct env config; verify required scopes |
| 5xx on read endpoints | MongoDB latency or index regression | DB connectivity, query paths | Roll back recent query/index change; add/fix indexes |
| 422 spikes after deploy | Schema validation regression | Endpoint schema diff, payload examples | Patch schema compatibility or publish client migration guidance |
| Fragment/folio access denied for valid users | Dynamic scope mismatch | Fragment/folio scope resolution; user scopes | Fix scope mapping or data-level scope assignments |
| Slow `/fragments` or `/corpus/query` | Heavy aggregation pipeline | Query filters, index coverage, DB resources | Optimize pipeline, add index, narrow query |
| Missing media | GridFS bucket mismatch or missing files | Bucket names, repository wiring | Restore bucket data; fix repository config |
| Local startup fails | Incomplete env configuration | `.env` values | Set missing values and restart |

Fast verification commands during an incident:

- `task test`
- `task lint`
- `task type`
- `task start`

## Related

- [Architecture](./01-architecture.md)
- [Data Model](./02-data-model.md)
- [API Contract](./03-api-contract.md)
- [Lifecycle and Compatibility](./04-lifecycle-and-compatibility.md)
- [Contributing](./06-contributing.md)

## Last Reviewed

2026-12-22

# Operations

Created: 2026-05-06
Last Reviewed: 2026-12-17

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
MONGODB_DB=<MongoDB database name; optional, defaults to the auth DB>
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

PRs are expected to be green on both before merge.

## Deployment

- Images are built from the repository `Dockerfile`.
- Deployments are versioned via the standard release flow for the
  ElectronicBabylonianLiterature org. Roll-forward and roll-back are at the
  container/image level.
- A deployment is considered healthy when the standard read paths
  (`/statistics`, `/fragments`, `/texts`, `/words`, `/signs`) return 2xx
  with baseline latency.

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
| `ebl.fragmentarium.migrate_cropped_images` | Clean up and regenerate cropped sign images from annotations (resolves orphaned image duplicates). | Rewrites the cropped image bucket. |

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

The helper script uses `mongodump` / `mongorestore` to copy data from a
source MongoDB instance. It excludes the `changelog` collection and the
`photos` / `folios` GridFS buckets. Defaults can be set via:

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

## Deploy positional transliteration search

These steps apply to [API #871](https://github.com/ElectronicBabylonianLiterature/ebl-api/pull/871). Review the [matching rules and optional in-memory index](./01-architecture.md#positional-transliteration-search) before the cutover. If the sign list is changing too, [inspect and repair both source streams](#rebuild-search-streams-after-a-sign-list-change) while traffic is drained and before rebuilding the postings.

The version 2 posting format is unchanged from the earlier PR draft. The write validator now checks distinct codes, strictly increasing BSON integer ordinals, source membership and complete coverage. If a draft version 2 guard was installed, remove it with that draft's `remove-guard` command while drained before installing this version.

Rehearse on an isolated copy using the actual MongoDB release and permissions. Save a restorable backup, the old application revision, collection options and indexes. Record baseline response IDs, counts, order and previews. Measure disk use, backfill time and write latency for long texts. The validator verifies postings on writes, including updates to unrelated fields.

1. Drain API traffic and stop all writers, importers and maintenance tasks. Keep them stopped until the validation below passes. The version 1 guard rejects version 2 writes.
2. If a version 1 guard exists, use the **old** release's `python -m ebl.io.fragments.canonical_index remove-guard`. Skip this when no guard exists. Stop for an unrelated validator. Never replace it manually.
3. Switch all code to this release while drained. Check the target of `MONGODB_URI` and `MONGODB_DB`. From the `ebl-api` repository root, run the [index commands](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/454a01e349322e97dd1fcda973cab2406bc525a4/ebl/io/fragments/canonical_index.py) against the intended primary using the release environment.

   ```sh
   python -m ebl.io.fragments.canonical_index inspect
   python -m ebl.io.fragments.canonical_index backfill
   python -m ebl.io.fragments.canonical_index inspect
   python -m ebl.io.fragments.canonical_index create-index
   python -m ebl.io.fragments.canonical_index prepare
   python -m ebl.io.fragments.canonical_index reconcile
   ```

4. Resolve malformed, newer-version and conflicting rows before proceeding. Require a complete inspection with every scanned row current. Reconciliation installs the ready guard only after full coverage and index compatibility checks. A failed reconciliation leaves the index unavailable for reads.
5. Verify the API identity can inspect collection options and indexes. Inspect unhinted execution statistics for `kur` and a rare sign with the normal query collation and permission filters. Require the intended index in the winning plan and exact results on the same snapshot. Compare guest and restricted scopes, repeated signs, alternatives, gaps, multiline windows, compound signs, combined lemmas, deep pages, counts and previews. Check edit, delete, reimport and transaction rollback behavior. Record intentional corrections separately.
6. Reopen traffic to the new release once. Measure browser and API latency separately from MongoDB aggregation. Monitor scan warnings, failed writes, index size and slow queries.

### Rollback

Drain again. Use this release's `remove-guard` only for its own validator. Preserve any edits accepted since cutover. Restore compatible version 1 derived fields from the authoritative current signs before re-enabling version 1 indexing. The old backfill refuses newer versions. If immediate rollback is necessary, run the old release with its canonical reads disabled and its guard absent while rebuilding the old derived fields. Verify parity and writer compatibility before reopening. Never restore an old snapshot over intervening edits.

## Rebuild search streams after a sign-list change

Use this offline procedure when a sign import or edit can change the canonical readings of stored text. Query compilation uses the current sign list immediately. Stored Library and Corpus streams can still encode old readings. The Library postings backfill reads existing streams, so it cannot repair that mismatch by itself.

### Prepare

1. Rehearse on an isolated copy. Back up the sign list, fragments, chapters, collection options and indexes. Record baseline search totals for affected readings.
2. Follow the [coordinated cutover](#deploy-positional-transliteration-search) for a storage upgrade. An old validator can reject the new postings. If an earlier draft validator is installed, use its own release to remove it while traffic is drained.
3. Drain API traffic and stop all editors, workers, importers and maintenance jobs. Keep them stopped until the final checks pass. Finish the sign-list import, then freeze the sign list. Confirm that `MONGODB_URI` and `MONGODB_DB` select the intended primary and database. Run the [stream maintenance commands](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/454a01e349322e97dd1fcda973cab2406bc525a4/ebl/io/sign_streams.py) from the `ebl-api` repository root in the release environment. The maintenance identity needs access to all relevant records, including restricted fragments and provenance data. Keep inspection logs private.

### Inspect without writing

```sh
python -m ebl.io.sign_streams fragments
python -m ebl.io.sign_streams chapters
```

Each command prints a `signList` SHA-256 digest of sign identifiers, readings, list numbers and Unicode assignments, followed by affected record identifiers and a final summary. Identical imports must produce the same digest for both targets before proceeding. Check the scanned counts against the expected collection sizes. A missing collection can report zero rows.

- A clean scan exits with status zero. A scan that finds stale or blocked rows exits with status one. A command error can also exit nonzero, so require a complete summary.
- Review stale rows and resolve all blocked rows before applying changes. A blocked row can have invalid stored text, unresolved readings, missing source data for an existing stream, or newer canonical metadata. The command preserves blocked rows. Fix the source or sign list and repeat inspection.
- The command uses the application serializers and sign visitors. Corpus streams follow manuscript order, including colophon and unplaced lines. Existing chapter signs are derived data and do not participate in source parsing.

### Apply reviewed changes

Set `SIGN_LIST_SHA256` to the reviewed digest. In a POSIX shell run

```sh
python -m ebl.io.sign_streams fragments --repair "$SIGN_LIST_SHA256"
python -m ebl.io.sign_streams chapters --repair "$SIGN_LIST_SHA256"
```

Each changed fragment gets its stream, sign revision and canonical postings in one write. Each changed chapter gets its manuscript streams and a new cache revision. The source tokens, access scopes, chapter lines and other editorial fields remain untouched. Compare-and-set filters check that the source and old derived fields still match inspection during that run. Each batch uses majority acknowledgement. The default batch size is 100. Lower it with `--batch-size` if storing large chapter updates.

The digest is checked before repair, before publishing batches and at completion. It does not lock the sign list. This is a sequence of per-document writes. An interruption, conflicting edit or changed digest can leave earlier writes in place. Keep traffic drained, investigate, and rerun both inspections. Repeat repair with the current reviewed digest until clean. To roll back a sign-list change, restore the previous sign list while drained and repeat this procedure against the current source text.

### Verify before reopening

1. Repeat both read-only scans. Require the reviewed digest, the expected document counts, all scanned records current and no blocked rows. For a storage upgrade complete the canonical index inspection and reconciliation in the cutover instructions.
2. Restart all API workers to clear memoized sign lookups and in-memory indexes. If aggregate sign export caching is enabled, expire the affected export entries or allow the configured 600-second timeout to elapse.
3. Compare newly resolved readings, removed readings, representative manuscript matches, restricted visibility, result order, exact counts and previews. Only reopen traffic after those checks pass.

## Related

- [Architecture](./01-architecture.md)
- [Data Model](./02-data-model.md)
- [API Contract](./03-api-contract.md)
- [Lifecycle and Compatibility](./04-lifecycle-and-compatibility.md)
- [Contributing](./06-contributing.md)

## Last Reviewed

2026-12-17

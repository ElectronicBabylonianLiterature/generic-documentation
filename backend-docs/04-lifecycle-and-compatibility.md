# Lifecycle and Compatibility

Created: 2026-05-06
Last Reviewed: 2026-12-22

## Purpose

Define how the eBL API evolves: versioning posture, what counts as
backward compatible vs. breaking, how deprecations are announced, and which
docs must move together with the code.

## Current Versioning Posture

The API is served as a single active surface. There is **no URI version
prefix** today (no `/v1/...`). The route catalog described in
[API Contract](./03-api-contract.md) is the live contract.

If a future change cannot be made backward compatible within this surface,
introducing a versioned namespace (or a parallel resource path) becomes part
of that change's plan.

## Backward-Compatible Changes

Allowed without ceremony, provided existing client behavior is preserved:

- Adding a new endpoint or route family.
- Adding optional request fields with sensible defaults.
- Adding fields to a response payload.
- Adding a new permitted value to an enum-like field, where clients that
  do not understand it can safely ignore it.
- Loosening validation in a way that only widens accepted input.
- Performance, persistence, or internal refactors that do not change
  observable contract behavior.

Examples in this codebase:

- A new `GET /fragments/{number}/<feature>` endpoint with no scope guard
  on a public dimension.
- An additional optional filter parameter on `/fragments/query` or
  `/corpus/query`.
- A new field in the dump output of a Marshmallow schema in
  `ebl/<domain>/application/*schema*.py`.

## Breaking Changes

The following count as breaking and require the deprecation lifecycle below:

- Removing or renaming an endpoint, route parameter, or query parameter.
- Removing or renaming a response field, or changing its type or semantics.
- Tightening validation so previously accepted requests are rejected.
- Changing or adding a required scope on an existing route
  (see [authorization coverage](./03-api-contract.md#authorization-coverage)).
- Changing the HTTP status produced by an exception
  (see [error mapping](./03-api-contract.md#error-mapping)).
- Migrating data in a way that changes how existing identifiers resolve.

## Deprecation Lifecycle

1. **Announce** — document the affected endpoint or field, the rationale,
   and the replacement path. Update the relevant section of
   [API Contract](./03-api-contract.md).
2. **Deprecate** — keep the old behavior working alongside the replacement
   for a defined compatibility window. Note the sunset date in release
   notes / changelog.
3. **Remove** — execute removal only after the announced sunset date and
   only when downstream consumers have been notified.

Removals must follow the announce → deprecate → remove order; do not skip
steps.

## How Deprecations Are Communicated

- **Repository changelog and GitHub releases** for `ebl-api` are the
  primary channel for announcement and sunset dates.
- **PR description** for the breaking change must list the deprecation
  entry, the replacement, and the planned sunset.
- The matching update to this directory's docs ships in the same PR.

## Coordinated Backend Rollouts

### Chapter Cache Workers

Old chapter readers, writers, and batch workers do not participate in the
shared cache protocol. Follow the
[quiescent activation and recovery procedure](./05-operations.md#chapter-display-cache-deployment-and-recovery)
when activating it, rolling back, or recovering from mixed worker versions.
Ordinary lease expiry does not replace that deployment procedure.

### Media Compatibility

The [current media contract](./03-api-contract.md#media-reads) keeps legacy
photo and thumbnail routes available with either media API setting.
In the planned API #869 rollout, both the
[media API](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/app.py#L134-L138)
and [legacy routes](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/media/application/media_access.py#L8-L9)
default to off. [Startup fails](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/fragmentarium/web/bootstrap.py#L63-L67)
if legacy routes are enabled without the media API.

#### Tag Signs cutover

1. Rehearse on an isolated replica set with a recoverable snapshot of the
   media registry, originals, derived files, fragments, annotation sets and
   history. Freeze annotation writes and stop old crop jobs before migration.
   Fragment-wide writers can overwrite photo-specific data.
2. Keep writes paused through [media preparation](./05-operations.md#media-index-preparation-and-rollout).
   Check for duplicate bindings before creating the unique partial index.
   Set `MEDIA_API_ENABLED=true`, remove legacy overrides and restart the API
   with `LEGACY_PHOTOS_ENABLED=false`. Confirm both legacy routes return 404.
3. Check authenticated listings, `original.annotationReady`, exact original
   bytes, upright displays, thumbnails, native zoom, bulk export and access
   denials. Verify detector PNG support and subprocess CPU, address space and
   temporary disk limits on the deployment runtime. Review historical sets.
4. Deploy the matching frontend built with
   [`REACT_APP_MEDIA_GALLERY_ENABLED=true`](https://github.com/ElectronicBabylonianLiterature/ebl-frontend/blob/5a5deeb7401a6496f509826e3e204187cd0177fd/src/fragmentarium/infrastructure/MediaGalleryProvider.tsx#L18-L26).
   Earlier [gallery builds](https://github.com/ElectronicBabylonianLiterature/ebl-frontend/blob/5a5deeb7401a6496f509826e3e204187cd0177fd/src/fragmentarium/ui/images/FragmentMediaGallery.tsx#L32-L45)
   can still offer legacy photos. Verify search and gallery use authorized
   media only, and the interesting-fragment sample uses active public PHOTO
   associations.
5. With legacy bucket access denied, save and reopen a test box. Compare its
   crop with the upright original and confirm a stale save returns 409.
   Reopen editing only to photo-specific writers after these checks pass.

#### Legacy retirement and rollback

Freeze writes before rollback. Retain the new records and binaries, archived
originals, unresolved records and [`mediaLegacyBlocks`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/f2a71e5023bc4adc3ad6d7cc68e96d7be00e5341/ebl/media/infrastructure/media_retention.py#L27-L39).
After detachment, replacement or deletion, a legacy filename may no longer
identify the restrictions on the original. Never resume fragment-wide writes
over bound annotation sets.

Keep legacy buckets blocked throughout recovery. Before reverting to a
version that checks only fragment access, block legacy reads independently
at the proxy or storage layer. Inventory other consumers before retiring
legacy storage. Follow [media recovery guidance](./05-operations.md#media-failure-recovery-and-deletion)
for interrupted uploads and cleanup.

### Findspot Filter Rollout

Before enabling clients that send `findspotId` or `findspotIds`, update every
serving backend replica to support these filters. Older replicas ignore them,
so a mixed-version rollout cannot guarantee findspot-restricted results.
Complete the [index preparation](./05-operations.md#findspot-filter-index)
as part of deployment. Keep filter-dependent clients disabled during a rollback
to an incompatible backend version.

## Governance Triggers

Before merging a contract-impacting change, confirm:

- [API Contract](./03-api-contract.md) reflects the new route, scope, or
  error mapping.
- [Architecture](./01-architecture.md) reflects any wiring or middleware
  change.
- [Data Model](./02-data-model.md) reflects any change to collections,
  indexes, GridFS buckets, or the `changelog`.
- [Operations](./05-operations.md) reflects any deployment, SLO, or
  troubleshooting impact.
- [Contributing](./06-contributing.md) reflects any new local-development
  obligation.
- A deprecation entry exists for breaking changes.

## Related

- [Overview](./00-overview.md)
- [API Contract](./03-api-contract.md)
- [Contributing](./06-contributing.md)

## Last Reviewed

2026-12-22

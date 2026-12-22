# Importing media in bulk with a manifest

Created: 2026-12-17
Last Reviewed: 2026-12-22

The manifest importer creates media records (photos or hand copies) for many
fragments at once. It reads a JSON manifest and a folder of image files, then
writes each image with its display and thumbnail representations and links it
to its fragments, references and access scopes.

It is a command of `ebl-api`:
[`ebl/io/media/import_manifest.py`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/io/media/import_manifest.py).
The manifest format is defined in
[`ebl/media/infrastructure/manifest_parsing.py`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/media/infrastructure/manifest_parsing.py).
Where this guide and the code disagree, the code is right.

## What the importer does and does not do

- **Create only.** It never updates or deletes an existing media record.
  Running the same manifest again is safe: items that already exist are
  reported, not written again.
- **Deterministic identifiers.** Each item's media id is derived from the
  manifest's `system` and the item's `fileId`. The same pair always gives the
  same media id, so `system` and `fileId` must never change once imported.
- **Validate before writing.** The importer validates the entire manifest
  before creating media records. If any item is `blocked` or `conflicting`,
  no media records are created. Once creation begins, each item is committed
  independently: if an error interrupts the import, the records already
  committed remain, and the same manifest can be used to resume (see
  [Recovering from an interrupted run](#recovering-from-an-interrupted-run)).
- **Database setup comes first.** Before it validates the items, `apply` may
  create database indexes and initialize the media write lock.

### Image limits

The importer accepts JPEG, PNG and WebP files of at most 512 MiB and
40,000,000 pixels (for example, 8,000 × 5,000). For images with several
frames, the pixels of all frames count together. Larger images are `blocked`.

These limits belong to this importer. Do not downsample original photographs
to fit them. For institutional photographs, use the
[institutional photo uploader](https://github.com/ElectronicBabylonianLiterature/ebl-api-data-preparation/blob/main/README.md#institutional-photo-uploads),
which has its own validation for JPEG originals above the pixel limit and
keeps the submitted file unchanged.

## Writing a manifest

A manifest is a JSON object with a `system` and a non-empty list of `items`.
The values in this example are illustrative:

```json
{
  "system": "arnaud-emar-vi-copies",
  "items": [
    {
      "file": "Msk.7222_p23.jpg",
      "fileId": "p23/Msk.7222",
      "type": "COPY",
      "fragments": ["Msk.7222"],
      "caption": "Obverse and reverse",
      "attribution": "Copy by D. Arnaud",
      "references": [
        { "id": "arnaud1985textes", "pages": "23", "notes": "No. 12" }
      ],
      "authorizedScopes": ["read:ARNAUD-media"]
    }
  ]
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `system` | yes | Name of the import (collection, volume or campaign). Part of every media id. No control characters. |
| `items[].file` | yes | Image path relative to the `--images` folder. Paths leaving that folder are rejected. |
| `items[].fileId` | yes | Stable identifier of the item within the system; unique in the manifest. No control characters. |
| `items[].type` | no | `COPY` (default) or `PHOTO`. |
| `items[].fragments` | yes | Museum numbers of the fragments shown: at least one, no duplicates. |
| `items[].caption` | no | Caption shown with the image. |
| `items[].attribution` | no | Credit line (author of the copy, photographer, institution). |
| `items[].references` | no | List of objects with an `id` and optional `pages` and `notes`. A list of plain id strings is rejected. Each `id` must be the exact `_id` of an entry in the eBL bibliography. |
| `items[].authorizedScopes` | by default | Scopes that may view the media, written exactly as defined in [`ebl/common/domain/scopes.py`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/common/domain/scopes.py). See [Access restrictions](#access-restrictions). |

All text values must be non-empty. Leave out `caption`, `attribution`, `pages`
or `notes` when there is nothing to say; do not send an empty string.

When you rerun or extend an earlier import, keep its original `system` and
`fileId` values. A different `fileId` for the same image is valid, but it
gives a different media id and therefore creates a second record.

### Access restrictions

A user who holds **any one** of the scopes in `authorizedScopes` passes the
media check. The permissions of the fragment are checked separately and still
apply.

By default, every item needs at least one scope. With `--allow-unrestricted`,
the importer also accepts items without scopes.

> **Warning.** Always write `authorizedScopes` explicitly. An empty list
> removes the media-level restriction, although fragment-level permissions
> still apply. `--allow-unrestricted` applies to the entire manifest and also
> accepts items where the field is missing or misspelled (for example
> `authorisedScopes`): they are imported without restriction and without a
> warning. Review the permissions of every item before using this flag, and
> preferably keep restricted and unrestricted media in separate manifests.

## Before you start

You need:

- A configured `ebl-api` checkout with Poetry and the backend dependencies
  installed (see the
  [`ebl-api` README](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/README.md)).
  Run all commands from its root folder.
- The database connection string in an environment variable, here
  `MONGODB_URI`. You pass the name of the variable with `--uri-env`; the
  connection string itself never appears on the command line.
- A MongoDB replica set or sharded cluster. `apply` refuses to run on a
  standalone server.
- A database account that may write media and create indexes.
- A folder for the report that you can write to. By default this is the
  folder of the manifest.

Rules for every run against a shared database:

- Run imports in an exclusive window: no other media writer may change the
  fragments in the manifest while the import runs.
- Every API instance must already run the version that contains the importer.
- Try the manifest on a development database before production.

## Running an import

1. Run a dry run. It writes nothing to the database and reports what `apply`
   would do.

   ```bash
   DB=ebldev

   poetry run python -m ebl.io.media.import_manifest dry-run \
     --manifest manifest.json --images images/ \
     --database "$DB" --uri-env MONGODB_URI
   ```

2. Read the report and fix every `blocked` or `conflicting` item. A
   successful dry run does not test everything `apply` needs: the replica
   set, the write permissions and the integrity checks of the media
   collections are only checked by `apply`.
3. Apply. `--confirm-database` must repeat the database name. Type it out, so
   that you never write to the wrong database by accident.

   ```bash
   poetry run python -m ebl.io.media.import_manifest apply \
     --manifest manifest.json --images images/ \
     --database "$DB" --uri-env MONGODB_URI \
     --confirm-database ebldev
   ```

4. Read the report again, then check the result in the frontend.

### Checking the result in the frontend

1. Open an affected fragment in the environment you imported into.
2. Go to the **Images** tab.
3. Find the imported photo or copy in the gallery. New media are added after
   the existing ones and are not made the primary image, so it may be on a
   later page of the gallery (**Next images**).
4. Check that the preview loads and that the original can be downloaded.
5. Check the caption, attribution, references, pages and notes.
6. For restricted media, check with two accounts: one that holds the scope,
   and one that can open the fragment but does not hold the scope. The second
   must not see the image.

If the tab is called **Photo** instead of **Images**, the gallery is switched
off in that environment. Do not import again. Ask the developers to check
`MEDIA_API_ENABLED=true` in the backend and
`REACT_APP_MEDIA_GALLERY_ENABLED=true` in the frontend build.

## Reading the report

The report is a JSON Lines file next to the manifest, named after the
manifest without its extension: `manifest.json` gives
`manifest.dry-run.<timestamp>.report.jsonl`. Reports are never overwritten.
Use `--report` to choose another file name.

A run that finishes also prints a summary. A run that stops prints the reason
to standard error instead, and its report may be partial. If the arguments,
the environment variable or the manifest are invalid, the run stops before
any report is created.

| Outcome | Meaning | What to do |
| --- | --- | --- |
| `would-create` | The item is valid and not yet imported. | Nothing. |
| `created` | The media record was written. | Nothing. |
| `already-present` | The existing media record matches the expected identity and descriptive metadata. The source image is not checked again or compared with the stored original. | Nothing. Replacing an image on disk does not update an existing media record. |
| `outdated` | The record exists, but its references, caption or attribution differ from the manifest. Not blocking; the record is left unchanged. | See [Correcting existing records](#correcting-existing-records). |
| `blocked` | A fragment, bibliography entry or image is missing or invalid, or the media is pending deletion. The reason is in the report. | Fix the cause and run again. |
| `conflicting` | A record with this id or source exists but differs in id, source, type, scopes or fragments. | Investigate; never change `system` or `fileId` to work around it. |
| `uncertain` | The database could not confirm whether the write was committed. The stored images are kept and listed in `handles`. | See [Recovering from an interrupted run](#recovering-from-an-interrupted-run). |

If `apply` finds a `blocked` or `conflicting` item, it stops and lists every
item in the report. Items marked `would-create` there were not written.

A line with `"stage": "initialization"` means that the database checks failed
before any item was processed. No media record was written.

### Exit codes

| Situation | Exit code | Report |
| --- | --- | --- |
| Successful run, also with `outdated` items | `0` | Complete |
| `reconcile` finds nothing | `0` | Empty |
| Dry run with `blocked` or `conflicting` items | `2` | Complete |
| `apply` with `blocked` or `conflicting` items | `1` | Complete; no media record written |
| `apply` interrupted by an error, or an `uncertain` item | `1` | Partial |
| Invalid manifest or unset environment variable | `1` | None |
| Invalid command-line arguments | `1` or `2` | None |

### Correcting existing records

The importer never changes an existing record, and there is no editing
function for media in the frontend or the API. Do not edit the database
yourself. Send the backend developers:

- the report line of the item, with its `fileId` and `mediaId`;
- the values that should change, and what they should be.

Correct the manifest as well, so that later runs report the item as
`already-present`. A replaced image also has to go through the developers.

## Recovering from an interrupted run

An interrupted or `uncertain` `apply` can leave stored images that no media
record uses. `reconcile` finds them for the items of a manifest. Follow these
steps in order:

1. Keep the original manifest and the report.
2. If an item is `uncertain`, wait until the database has settled: its
   transaction may still be committed.
3. Make sure that nobody else is writing media for these fragments.
4. List the leftover images. Add `--allow-unrestricted` if the manifest has
   items without scopes.

   ```bash
   poetry run python -m ebl.io.media.import_manifest reconcile \
     --manifest manifest.json --database "$DB" --uri-env MONGODB_URI
   ```

5. Review the report. It lists the `handles` of the leftover files for each
   media id, and the summary counts handles, not images. One imported image
   can have several handles: the original, the display version and the
   thumbnails.
6. If there are any, delete them:

   ```bash
   poetry run python -m ebl.io.media.import_manifest reconcile \
     --manifest manifest.json --database "$DB" --uri-env MONGODB_URI \
     --delete --confirm-database ebldev
   ```

   Files used by a media record, and files of media pending deletion, are not
   removed.
7. Run `reconcile` once more without `--delete`. It should report
   `"orphaned": 0`.
8. Run `apply` again with the same `system` and `fileId` values. Items that
   were already committed are reported as `already-present`.

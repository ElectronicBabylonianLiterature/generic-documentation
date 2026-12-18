# Importing media in bulk with a manifest

Created: 2026-12-17
Last Reviewed: 2026-12-17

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
- **All or nothing per run.** `apply` first plans every item. If any item is
  `blocked` or `conflicting`, nothing is written.
- **Checks before writing.** Fragments and bibliography entries must exist;
  image files must be JPEG, PNG or WebP, within the size and pixel limits of
  the media architecture.

## Writing a manifest

A manifest is a JSON object with a `system` and a non-empty list of `items`:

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
| `system` | yes | Name of the import (collection, volume or campaign). Part of every media id. |
| `items[].file` | yes | Image path relative to the `--images` folder. Paths leaving that folder are rejected. |
| `items[].fileId` | yes | Stable identifier of the item within the system; unique in the manifest. |
| `items[].type` | no | `COPY` (default) or `PHOTO`. |
| `items[].fragments` | yes | Museum numbers of the fragments shown; no duplicates. |
| `items[].caption` | no | Caption shown with the image. |
| `items[].attribution` | no | Credit line (author of the copy, photographer, institution). |
| `items[].references` | no | Bibliography entries with optional `pages` and `notes`. Each `id` must exist in the eBL bibliography. |
| `items[].authorizedScopes` | yes | Scopes that may view the media, written exactly as defined in [`ebl/common/domain/scopes.py`](https://github.com/ElectronicBabylonianLiterature/ebl-api/blob/master/ebl/common/domain/scopes.py). |

An empty `authorizedScopes` list makes the media public. This is refused unless
the command is given `--allow-unrestricted`, so that no restricted material is
published by accident.

## Running an import

The database connection is read from an environment variable that you name
with `--uri-env`; the URI itself never appears on the command line.

1. Run a dry run. It writes nothing and reports what `apply` would do.

   ```bash
   poetry run python -m ebl.io.media.import_manifest dry-run \
     --manifest manifest.json --images images/ \
     --database <database> --uri-env MONGODB_URI
   ```

2. Read the report and fix every `blocked` or `conflicting` item.
3. Apply. `--confirm-database` must repeat `--database`.

   ```bash
   poetry run python -m ebl.io.media.import_manifest apply \
     --manifest manifest.json --images images/ \
     --database <database> --uri-env MONGODB_URI \
     --confirm-database <database>
   ```

4. Check the report and the media in the eBL frontend.

Rules for every run against a shared database:

- Run imports in an exclusive window: no other media writer may change the
  fragments in the manifest while the import runs.
- Every API instance must already run the version that contains the importer.
- Try the manifest on a development database before production.

## Reading the report

Each run prints a summary and writes a JSON Lines report next to the
manifest, named `<manifest>.<command>.<timestamp>.report.jsonl`. Reports are
never overwritten. Use `--report` to choose a new file name.

| Outcome | Meaning | What to do |
| --- | --- | --- |
| `would-create` | Dry run: the item is ready. | Nothing. |
| `created` | Apply: the media record was written. | Nothing. |
| `already-present` | The media record exists and matches. | Nothing. |
| `outdated` | The record exists, but its references, caption or attribution differ from the manifest. Not blocking. | Correct the media record directly; the importer does not update it. |
| `blocked` | A fragment, bibliography entry or image is missing or invalid, or the media is pending deletion. The reason is in the report. | Fix the manifest, images or database and run again. |
| `conflicting` | A record with this id or source exists but differs in identity (type, scopes, fragments or source). | Investigate; never change `system` or `fileId` to work around it. |
| `uncertain` | The database could not confirm whether the write committed. The staged images are kept and listed in `handles`. | Wait for the database to settle, run the same manifest again, then reconcile. |

A line with `"stage": "initialization"` means the database integrity checks
failed before any item was processed. No item was written.

Exit codes: `0` success, `1` the run stopped (the reason is printed), `2` the
run finished with `blocked` or `conflicting` items.

## Cleaning up after an interrupted run

An interrupted or `uncertain` apply can leave stored images that no media
record references. `reconcile` finds them for the items of a manifest:

```bash
poetry run python -m ebl.io.media.import_manifest reconcile \
  --manifest manifest.json --database <database> --uri-env MONGODB_URI
```

To delete them, add `--delete --confirm-database <database>`. Images of
existing records and of media pending deletion are never removed. Then run
`apply` again. Pass `--allow-unrestricted` to `reconcile` if the manifest
has public items.

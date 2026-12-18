# Generic Documentation for eBL

Created: 2026-04-21
Last Reviewed: 2026-05-12

This repository collects technical and editorial documentation for the
[Electronic Babylonian Library (eBL)](https://www.ebl.lmu.de/) platform.
It is the entry point for backend and frontend contributors and editors.

## Primary Documentation Sets

- [Backend (ebl-api)](backend-docs/README.md) — architecture, data model,
  API contract, lifecycle, operations, and contribution rules.
- [Frontend (ebl-frontend)](frontend-docs/README.md) — architecture, data
  and API integration, routes and features, build and operations.

## Editorial Guides

- [eBL Coding Standards](guides/codingStandards.md)
- [Editorial conventions (Corpus)](guides/editorialConventionsCorpus.md)
- [Editorial conventions (Library)](guides/editorialConventionsLibrary.md)
- [eBL ATF and other ATF flavors](guides/atfFlavors.md)
- [Adding references to eBL](guides/addingReferences.md)
- [Rules for normalizing names in cuneiform texts](guides/properNames.md)
- [Adding dossiers](guides/dossiers.md)
- [Manual for mapping cuneiform tablets](guides/mappingCuneiformTablets.md)
- [Creating photo montages of tablets to check joins](guides/photoMontagesJoins.md)
- [Importing media in bulk with a manifest](guides/importingMediaManifests.md)

## Tools

Standalone utilities live under [tools/](tools/README.md):

- [tools/atf-importer-runner/](tools/atf-importer-runner/README.md) —
  interactive runner around the ATF importer.
- [tools/cuneiform-tablet-stitch-tools/](tools/cuneiform-tablet-stitch-tools/) —
  Photoshop actions and JSX scripts for stitching and scaling tablet
  photographs.

## Project Background

For an overview of the eBL project, its scientific goals, and its AI work,
see the [project website](https://www.ebl.lmu.de/) and the
[Fragmentarium](https://www.ebl.lmu.de/fragmentarium).

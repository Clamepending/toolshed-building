# Toolshed Building

Repo-first BuildingHub package for Toolshed.

Build new Agent Town buildings, prepare BuildingHub submissions, and keep the Vibe Research operating map close at hand.

This package mirrors the reviewed BuildingHub manifest for `toolshed`. Installing the building contributes setup guidance, Agent Town placement metadata, and agent-facing capability notes only. It does not grant credentials, run service actions, or install executable code from this repository.

## What It Connects

- Uses the local building docs, core manifest registry, and optional BuildingHub catalog workflow. Community buildings stay manifest-only until reviewed.
- Tool surface: `VIBE_RESEARCH_BUILDING_GUIDES_DIR`
- Tool surface: `VIBE_RESEARCH_BUILDING_GUIDES_INDEX`
- Tool surface: `SDK`
- Endpoint: none declared
- Capability: `VIBE_RESEARCH_BUILDING_GUIDES_DIR`
- Capability: `VIBE_RESEARCH_BUILDING_GUIDES_INDEX`
- Capability: `SDK`

## Setup Expectations

1. Read the map: Understand buildings, Library memory, settings, occupations, automations, and communications before adding new surfaces.
2. Draft a manifest: Copy a BuildingHub template or add a first-party manifest with a stable id, setup variables, and Agent Town visual shape.
3. Validate and publish: Run the catalog validator, rebuild registry.json, and open a reviewed BuildingHub pull request when the building is community-safe.

## Safety Notes

- Keep secrets, tokens, private keys, account IDs, local-only data, transcripts, screenshots, and private user content out of this package repository and the BuildingHub catalog.
- Treat this repository as declarative metadata. Executable helpers belong in separately reviewed integrations.
- No secret setup variables are declared in this manifest.

## Source Files

- `buildinghub/building.json` is the source manifest submitted to BuildingHub.
- `assets/thumbnail.svg` is the catalog thumbnail.
- `docs/review-notes.md` records the review checklist for this version.



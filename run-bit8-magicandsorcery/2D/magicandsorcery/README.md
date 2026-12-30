# RUN Bit8 Magic and Sorcery

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 8 hand-held items, 6 props, 8 effect sprites.

## Contents

- **8 hand-held items** (`weapons/`): `runic-wand`, `crystal-orb`, `astral-staff`, `hex-censer`, `blood-athame`, `frost-scepter`, `storm-rod`, `grimoire-floating`. Cells: 24x24 px. Views for each sprite: 16. 1px ink outline.
- **6 props** (`props/`): `crystal-ball`, `alembic-still`, `enchanting-pedestal`, `floating-candles`, `portal-mirror`, `rune-lectern`. Cells: 24x24 px. Views for each sprite: 1. 1px ink outline.
- **8 effect sprites** (`fx/`): `arcane-sigil`, `meteor-fall`, `chain-lightning`, `void-vortex`, `chrono-pulse`, `sunbeam-pillar`, `soul-drain`, `mirror-ward`. Cells: 24x24 px. Views for each sprite: 1. No outline.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-magicandsorcery-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-magicandsorcery-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-magicandsorcery/2D/magicandsorcery
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

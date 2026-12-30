# RUN Bit8 Builders (8 Trades and Construction Site Props)

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 8 animated character and creature sprites, 8 props.

## Contents

- **8 animated character and creature sprites** (`characters/`): `carpenter`, `stonemason`, `architect`, `roofer`, `ironworker`, `timber-hauler`, `sapper`, `siege-engineer`. Cells: 32x32 px. Views for each sprite: 8. 1px ink outline.
- **8 props** (`props/`): `pulley-crane`, `mortar-mixer`, `wooden-scaffolding`, `lumber-stack`, `brick-pallet`, `wheelbarrow-loaded`, `sawhorse-plank`, `blueprint-table`. Cells: 26x21, 26x25, 27x20, 28x21, 29x22, 29x32, 36x35 px. Views for each sprite: 1. 1px ink outline.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-builders-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-builders-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-builders/2D/builders
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

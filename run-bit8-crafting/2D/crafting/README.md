# RUN Bit8 Crafting (Workstations, Resources & Artisans)

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 2 animated character and creature sprites, 26 props.

## Contents

- **2 animated character and creature sprites** (`characters/`): `blacksmith`, `alchemist`. Cells: 24x24 px. Views for each sprite: 8. 1px ink outline.
- **26 props** (`props/`): `forge-anvil`, `smelter-furnace`, `alchemy-table`, `enchanting-altar`, `carpentry-bench`, `weaving-loom`, `cooking-hearth`, `tannery-rack`, `gem-cutter`, `sawmill-table`, `res-wood`, `res-stone`, `res-iron-ore`, `res-gold-ore`, `res-crystal`, `res-ingot`, `res-plank`, `res-cloth`, `res-leather`, `res-herb`, `res-potion-red`, `res-potion-blue`, `res-bread`, `res-meat`, `res-fish`, `res-coin-pile`. Cells: 16x16, 24x16, 24x24, 32x24 px. Views for each sprite: 1. 1px ink outline.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-crafting-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-crafting-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-crafting/2D/crafting
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

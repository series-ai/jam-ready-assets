# RUN Bit8 Market Towns

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 2 animated character and creature sprites, 17 props, 53 structure modules, 4 decals.

## Contents

- **2 animated character and creature sprites** (`characters/`): `hen`, `chick`. Cells: 24x24 px. Views for each sprite: 8. 1px ink outline.
- **17 props** (`props/`): `bed`, `table`, `chair`, `bookshelf`, `fireplace`, `tavern-counter`, `shop-counter`, `rug`, `wardrobe`, `barrel-rack`, `crate-stack`, `wall-shelf`, `market-stall`, `stone-well`, `signpost`, `lamppost`, `hand-cart`. Cells: 16x16, 16x24, 24x16, 24x24 px. Views for each sprite: 1. 1px ink outline.
- **53 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **4 decals** (`decals/`): `scorch`, `moss`, `ash`, `remains`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-towns-preview.png` — 4x contact sheet with one picture of each sprite sheet, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-towns-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-towns/2D/towns
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

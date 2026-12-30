# RUN Bit8 Lost Jungle (Biome, Temple WFC, Props & Dinosaurs)

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 3 animated character and creature sprites, 10 props, 4 terrain materials, 24 structure modules, 3 decals.

## Contents

- **3 animated character and creature sprites** (`characters/`): `raptor`, `stegosaurus`, `triceratops`. Cells: 32x32 px. Views for each sprite: 8. 1px ink outline.
- **10 props** (`props/`): `jungle-palm`, `giant-fern`, `stone-idol`, `mossy-altar`, `carved-totem`, `vine-arch`, `tropical-bloom`, `temple-brazier`, `broken-pillar`, `poison-plant`. Cells: 16x16, 16x24, 16x32, 24x16, 24x24, 32x32 px. Views for each sprite: 1. 1px ink outline.
- **4 terrain materials** (`terrain/`): `jungle-floor`, `jungle-loam`, `temple-stone`, `jungle-water`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **24 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **3 decals** (`decals/`): `scorch`, `ash`, `remains`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-lost-jungle-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-lost-jungle-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-lost-jungle/2D/lost-jungle
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

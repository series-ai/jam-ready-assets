# RUN Bit8 Tiny Overworld

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 15 props, 6 terrain materials.

## Contents

- **15 props** (`props/`): `ow-village`, `ow-castle`, `ow-tower`, `ow-dungeon-mouth`, `ow-cave`, `ow-camp`, `ow-port`, `ow-ruins`, `ow-shrine`, `ow-mountain-peak`, `ow-bridge-icon`, `ow-quest-flag`, `token-hero-party`, `token-caravan`, `token-airship`. Cells: 16x16 px. Views for each sprite: 1. 1px ink outline.
- **6 terrain materials** (`terrain/`): `ow-plains`, `ow-forest`, `ow-desert`, `ow-snow`, `ow-volcanic`, `ow-ocean`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-tiny-overworld-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-tiny-overworld-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-tiny-overworld/2D/tiny-overworld
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

# RUN Bit8 Gloom Hollows

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 2 animated character and creature sprites, 10 props, 3 terrain materials, 39 structure modules, 4 decals.

## Contents

- **2 animated character and creature sprites** (`characters/`): `bog-hag`, `hollow-stalker`. Cells: 32x32 px. Views for each sprite: 8. 1px ink outline.
- **10 props** (`props/`): `willow-lantern`, `bubbling-bog-pot`, `glowing-spore-stump`, `gnarled-dead-tree`, `hanging-cage-root`, `mossy-waystone`, `bramble-hedge`, `rotten-log-bridge`, `crow-perch-post`, `fungal-shelf`. Cells: 24x24, 24x32 px. Views for each sprite: 1. 1px ink outline.
- **3 terrain materials** (`terrain/`): `hollow-peat`, `root-trail`, `mist-mire`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **39 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **4 decals** (`decals/`): `crow-tracks`, `snapped-briar`, `spore-print`, `witch-knot`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-gloom-hollows-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-gloom-hollows-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-gloom-hollows/2D/gloom-hollows
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

# RUN Bit8 Modern Town

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 12 props, 3 terrain materials, 33 structure modules, 4 decals.

## Contents

- **12 props** (`props/`): `traffic-light`, `street-lamp-modern`, `vending-machine`, `park-bench`, `fire-hydrant`, `mailbox`, `trash-bin`, `bus-stop-sign`, `bicycle-rack`, `planter-box`, `cafe-table`, `compact-car`. Cells: 16x16, 16x24, 16x32, 24x16, 24x24, 24x32, 32x24 px. Views for each sprite: 1. 1px ink outline.
- **3 terrain materials** (`terrain/`): `asphalt-road`, `sidewalk-tile`, `park-pond`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **33 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **4 decals** (`decals/`): `painted-road-stripe`, `manhole-cover`, `storm-grate`, `park-leaves`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-modern-town-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-modern-town-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-modern-town/2D/modern-town
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

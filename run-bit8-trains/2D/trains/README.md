# RUN Bit8 Trains

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 14 props, 3 terrain materials, 30 structure modules, 4 decals.

## Contents

- **14 props** (`props/`): `steam-locomotive`, `rail-signal`, `coal-furnace`, `passenger-car`, `cargo-boxcar`, `flatbed-car`, `rail-track-h`, `rail-track-v`, `rail-track-turn`, `water-tower`, `luggage-cart`, `ticket-booth`, `crossing-gate`, `coal-pile`. Cells: 16x16, 16x24, 24x16, 24x24, 24x32, 32x24, 32x32 px. Views for each sprite: 1. 1px ink outline on 11 of 14.
- **3 terrain materials** (`terrain/`): `gravel-ballast`, `station-platform`, `river-crossing`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **30 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **4 decals** (`decals/`): `coal-scatter`, `oil-stain`, `ballast-cracks`, `platform-warning-line`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-trains-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-trains-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-trains/2D/trains
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

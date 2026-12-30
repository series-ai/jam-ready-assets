# RUN Bit8 Space Derelict

Modular 8x8 micro-pixel asset pack (style `grim-block`). Contents: 6 animated character and creature sprites, 14 props, 2 effect sprites, 3 terrain materials, 31 structure modules, 4 decals.

## Contents

- **6 animated character and creature sprites** (`characters/`): `spitter`, `swarmling`, `drone`, `turret-bot`, `android`, `spider-mine`. Cells: 24x24 px. Views for each sprite: 8. No outline.
- **14 props** (`props/`): `cryo-pod`, `med-bed`, `command-console`, `holo-table`, `server-rack`, `gear-locker`, `cargo-pallet`, `reactor-core`, `containment-tube`, `gun-rack`, `airlock-panel`, `cable-bundle`, `fire-trap`, `projectile-trap`. Cells: 16x16, 16x24, 24x16, 24x24 px. Views for each sprite: 1. No outline.
- **2 effect sprites** (`fx/`): `plasma-bolt`, `trap-explosion`. Cells: 16x16, 24x24 px. Views for each sprite: 1. No outline.
- **3 terrain materials** (`terrain/`): `deck-grate`, `corridor-tile`, `hull-breach-void`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **31 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **4 decals** (`decals/`): `scorch`, `oil`, `dust`, `remains`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-spacederelict-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-spacederelict-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-spacederelict/2D/space-derelict
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

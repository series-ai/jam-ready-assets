# RUN Bit8 Towers

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 12 props, 3 terrain materials, 43 structure modules, 4 decals.

## Contents

- **12 props** (`props/`): `wizard-spire-tower`, `fire-beacon-tower`, `tesla-coil-tower`, `windmill-watchtower`, `archer-guard-tower`, `cannon-bastion-tower`, `bell-clock-tower`, `wooden-lookout-tower`, `ruined-watchtower`, `stone-turret-wall`, `tower-banner-pike`, `ammo-barrel-stack`. Cells: 24x48, 32x32, 32x48 px. Views for each sprite: 1. 1px ink outline.
- **3 terrain materials** (`terrain/`): `bastion-cobble`, `parapet-stone`, `keep-moat`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **43 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **4 decals** (`decals/`): `rook-inlay`, `shot-crater`, `cart-ruts`, `sentry-compass`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-towers-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-towers-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-towers/2D/towers
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

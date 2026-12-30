# RUN Bit8 Temple of the Snake God

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 2 animated character and creature sprites, 10 props, 3 terrain materials, 39 structure modules, 4 decals.

## Contents

- **2 animated character and creature sprites** (`characters/`): `serpent-cultist`, `naga-guardian`. Cells: 32x32 px. Views for each sprite: 8. 1px ink outline.
- **10 props** (`props/`): `venom-fountain`, `serpent-brazier`, `acid-cauldron`, `cobra-statue`, `fang-pillar`, `sacrificial-altar`, `jade-idol`, `egg-clutch-nest`, `coiled-relief-wall`, `golden-chalice-stand`. Cells: 16x24, 16x32, 24x16, 24x24, 24x32 px. Views for each sprite: 1. 1px ink outline.
- **3 terrain materials** (`terrain/`): `temple-flagstone`, `serpent-mosaic`, `venom-basin`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **39 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **4 decals** (`decals/`): `creeping-moss`, `shed-scales`, `serpent-seal`, `split-slab`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-temple-of-the-snake-god-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-temple-of-the-snake-god-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-temple-of-the-snake-god/2D/temple-of-the-snake-god
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

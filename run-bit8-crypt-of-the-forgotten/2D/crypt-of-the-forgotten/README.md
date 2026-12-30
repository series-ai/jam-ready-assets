# RUN Bit8 Crypt of the Forgotten

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 2 animated character and creature sprites, 10 props, 3 terrain materials, 39 structure modules, 4 decals.

## Contents

- **2 animated character and creature sprites** (`characters/`): `crypt-wraith`, `tomb-knight`. Cells: 32x32 px. Views for each sprite: 8. 1px ink outline.
- **10 props** (`props/`): `soul-brazier`, `flicker-sconce`, `cursed-reliquary`, `stone-sarcophagus`, `skull-niche-wall`, `verdigris-urn`, `broken-effigy`, `iron-offering-box`, `bone-chandelier`, `sealed-crypt-door`. Cells: 16x24, 24x24, 24x32, 32x32 px. Views for each sprite: 1. 1px ink outline.
- **3 terrain materials** (`terrain/`): `catacomb-slate`, `ossuary-tile`, `sunken-crypt-pool`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.
- **39 structure modules** (`structures/`): tile-exact modules with 6 states each (`site -> frame -> complete -> damaged -> ruined -> rubble`).
- **4 decals** (`decals/`): `scattered-bones`, `vault-crack`, `soul-trace`, `funerary-key`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-crypt-of-the-forgotten-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material, each structure module.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-crypt-of-the-forgotten-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-crypt-of-the-forgotten/2D/crypt-of-the-forgotten
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

# RUN Bit8 Forest Dwellers (Woodland Spirits, Beasts & Fae)

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 10 animated character and creature sprites.

## Contents

- **10 animated character and creature sprites** (`characters/`): `dryad`, `satyr`, `pixie`, `mushroom-kin`, `bark-stalker`, `briar-boar`, `stag-spirit`, `will-o-wisp`, `forest-imp`, `owl-sage`. Cells: 32x32 px. Views for each sprite: 8. 1px ink outline.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-forest-dwellers-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-forest-dwellers-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-forest-dwellers/2D/forest-dwellers
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

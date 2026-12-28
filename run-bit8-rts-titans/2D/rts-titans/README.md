# RUN Bit8 RTS Titans (7 Boss Walkers with Turrets & a Light Fighter)

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 8 animated character and creature sprites, 7 hand-held items.

## Contents

- **8 animated character and creature sprites** (`characters/`): `dredge-mother`, `acid-strider`, `impaler-matriarch`, `zenith-tripod`, `astrolabe-titan`, `siege-strider`, `colossus-mech`, `dart-fighter`. Cells: 40x40, 48x40, 64x56, 72x64 px. Views for each sprite: 8. 1px ink outline.
- **7 hand-held items** (`characters/`): `dredge-mother-turret`, `acid-strider-turret`, `impaler-matriarch-turret`, `zenith-tripod-turret`, `astrolabe-titan-turret`, `siege-strider-turret`, `colossus-mech-turret`. Cells: 56x56, 64x56, 72x56, 72x64 px. Views for each sprite: 16. 1px ink outline.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-rts-titans-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-rts-titans-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-rts-titans/2D/rts-titans
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

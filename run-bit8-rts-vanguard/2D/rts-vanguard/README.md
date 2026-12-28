# RUN Bit8 RTS Vanguard (Hero, Worker, Vehicles with Turrets & Base Buildings)

Modular 8x8 micro-pixel asset pack (style `grim-block`). Contents: 19 animated character and creature sprites, 6 hand-held items, 10 props.

## Contents

- **19 animated character and creature sprites** (`characters/`): `marshal`, `hover-mule`, `hover-mule-loaded`, `mortar-rig`, `siege-tank`, `goliath-walker`, `rig-bot`, `exo-engi`, `drop-scout`, `flamer-exo`, `flak-halftrack`, `strider-mech`, `hover-trike`, `rail-crawler`, `wasp-rotor`, `bomber-wing`, `valkyrie`, `drop-barge`, `sky-dreadnought`. Cells: 32x24, 32x32, 40x32, 48x40 px. Views for each sprite: 8. No outline.
- **6 hand-held items** (`characters/`): `mortar-rig-turret`, `siege-tank-turret`, `goliath-walker-turret`, `flak-halftrack-turret`, `strider-mech-turret`, `rail-crawler-turret`. Cells: 32x32, 40x32, 48x40 px. Views for each sprite: 16. No outline.
- **10 props** (`buildings/`): `bastion`, `depot`, `barracks`, `factory`, `starport`, `refinery`, `gun-emplacement`, `watchtower`, `medpad`, `extraction-beacon`. Cells: 48x48 px. Views for each sprite: 1. No outline.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-rts-vanguard-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-rts-vanguard-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-rts-vanguard/2D/rts-vanguard
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

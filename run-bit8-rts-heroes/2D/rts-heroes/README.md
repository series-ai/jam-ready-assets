# RUN Bit8 RTS Heroes (24 Heroes of 5 Factions, 5 with Turrets)

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 24 animated character and creature sprites, 5 hand-held items.

## Contents

- **24 animated character and creature sprites** (`characters/`): `jump-captain`, `ghost-marksman`, `shield-walker`, `flame-medic`, `sun-archon`, `dish-strider`, `eclipse-blade`, `star-oracle`, `sun-bulwark`, `brood-alpha`, `venom-matriarch`, `cyst-juggernaut`, `sting-stalker`, `spore-shaman`, `iron-warden`, `dust-runner`, `forge-smith`, `scrap-tinker`, `canyon-falconer`, `rift-exorcist`, `bone-sovereign`, `abyss-seraph`, `bell-cantor`, `grave-knight`. Cells: 32x32, 40x32, 40x40, 48x40, 48x48 px. Views for each sprite: 8. 1px ink outline.
- **5 hand-held items** (`characters/`): `shield-walker-turret`, `dish-strider-turret`, `cyst-juggernaut-turret`, `iron-warden-turret`, `bone-sovereign-turret`. Cells: 48x48 px. Views for each sprite: 16. 1px ink outline.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-rts-heroes-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-rts-heroes-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-rts-heroes/2D/rts-heroes
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

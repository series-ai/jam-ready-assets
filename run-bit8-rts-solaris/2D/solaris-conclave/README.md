# RUN Bit8 RTS Solaris Conclave (Sun Infantry, Flyers & Walkers with Turrets)

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 24 animated character and creature sprites, 4 hand-held items, 7 props.

## Contents

- **24 animated character and creature sprites** (`characters/`): `dawn-blade`, `sun-lancer`, `solar-arcanist`, `solar-archer`, `orrery-weaver`, `null-beacon`, `crescent-dart`, `prism-colossus`, `sun-golem`, `sun-wisp`, `glyph-servitor`, `prism-scribe`, `aegis-guard`, `shard-adept`, `mirage-wraith`, `sun-chariot`, `quad-strider`, `tri-skimmer`, `obelisk-barge`, `sun-scythe`, `solar-sloop`, `sky-carrier`, `solar-ark`, `astrolabe-flagship`. Cells: 32x32, 40x40, 48x40 px. Views for each sprite: 8. 1px ink outline.
- **4 hand-held items** (`characters/`): `prism-colossus-turret`, `sun-golem-turret`, `quad-strider-turret`, `obelisk-barge-turret`. Cells: 48x40 px. Views for each sprite: 16. 1px ink outline.
- **7 props** (`buildings/`): `solaris-nexus`, `solaris-pylon`, `solaris-harvester`, `solaris-gate`, `solaris-forge`, `solaris-dock`, `solaris-turret`. Cells: 48x48 px. Views for each sprite: 1. 1px ink outline.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-rts-solaris-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-rts-solaris-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-rts-solaris/2D/solaris-conclave
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

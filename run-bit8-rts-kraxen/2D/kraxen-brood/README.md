# RUN Bit8 RTS Kraxen Brood (Insect & Bio-Artillery Units)

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 24 animated character and creature sprites, 3 hand-held items, 7 props.

## Contents

- **24 animated character and creature sprites** (`characters/`): `swarmling`, `mantis-ripper`, `brood-stalker`, `quill-fiend`, `leech-weaver`, `shell-behemoth`, `artillery-beetle`, `bio-wyvern`, `grub-mite`, `tusk-digger`, `spore-carrier`, `bile-tick`, `venom-cobra`, `spore-mantis`, `burrow-lurker`, `scarab-roller`, `scorpion-lash`, `sail-hound`, `bone-centipede`, `locust-wasp`, `sickle-swallow`, `brood-manta`, `hive-zeppelin`, `leviathan-wyrm`. Cells: 40x32, 40x40, 40x48, 48x32, 48x40, 48x48 px. Views for each sprite: 8. 1px ink outline.
- **3 hand-held items** (`characters/`): `shell-behemoth-turret`, `artillery-beetle-turret`, `scorpion-lash-turret`. Cells: 40x40 px. Views for each sprite: 16. 1px ink outline.
- **7 props** (`buildings/`): `kraxen-spire`, `kraxen-cyst`, `kraxen-extractor`, `kraxen-spawner`, `kraxen-lab`, `kraxen-roost`, `kraxen-colony`. Cells: 48x48 px. Views for each sprite: 1. 1px ink outline.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-rts-kraxen-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-rts-kraxen-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-rts-kraxen/2D/kraxen-brood
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

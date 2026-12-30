# RUN Bit8 RTS Hollow Choir (Undead & Eldritch Units, Boss & Structures)

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 5 animated character and creature sprites, 1 hand-held item, 5 props.

## Contents

- **5 animated character and creature sprites** (`characters/`): `rift-crawler`, `void-wraith`, `gaze-abomination`, `dread-behemoth`, `ossuary-stilter`. Cells: 40x32, 40x40, 48x48 px. Views for each sprite: 8. 1px ink outline.
- **1 hand-held item** (`characters/`): `ossuary-stilter-tower`. Cells: 40x40 px. Views for each sprite: 16. 1px ink outline.
- **5 props** (`buildings, props/`): `rift-monolith`, `rift-conduit`, `gaze-obelisk`, `reliquary`, `fallen-husk`. Cells: 32x24, 48x48 px. Views for each sprite: 1. 1px ink outline.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-rts-hollow-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-rts-hollow-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-rts-hollow/2D/hollow-choir
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

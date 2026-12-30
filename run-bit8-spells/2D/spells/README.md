# RUN Bit8 Spells

Modular 8x8 micro-pixel asset pack (style `glow-fx-1px`). Contents: 30 effect sprites.

## Contents

- **30 effect sprites** (`fx/`): `fire-aura`, `fire-aura-back`, `fire-aura-front`, `fire-burst`, `fire-ground`, `ice-aura`, `ice-aura-back`, `ice-aura-front`, `ice-burst`, `ice-ground`, `poison-aura`, `poison-aura-back`, `poison-aura-front`, `poison-burst`, `poison-ground`, `electric-aura`, `electric-aura-back`, `electric-aura-front`, `electric-burst`, `electric-ground`, `slash-arc`, `pierce-thrust`, `hit-spark`, `heal-ring`, `heal-ring-back`, `heal-ring-front`, `shield-ward`, `shield-ward-back`, `shield-ward-front`, `status-fx`. Cells: 16x16, 24x24 px. Views for each sprite: 1. 1px ink outline on 1 of 30.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-spells-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-spells-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-spells/2D/spells
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

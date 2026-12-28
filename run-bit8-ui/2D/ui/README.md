# RUN Bit8 UI

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 15 UI sheets.

## Contents

- **15 UI sheets** (`ui/`): `panels`, `buttons`, `bars`, `inventory-grid`, `inventory-slot`, `panel-overlays`, `labels-tags`, `cursors`, `selectors`, `day-night-dial`, `icons-weapons-gear`, `icons-consumables-loot`, `icons-skills-status`, `emotes`, `pixel-font`. Cells: 16x16, 24x24, 32x16, 32x32, 48x16, 64x64 px. Views for each sprite: 1. 1px ink outline.
- **3 alternative palettes** (`paletteVariants` in `meta/pack.json`): `stylized`, `grim`, `scifi`.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-ui-preview.png` — 4x contact sheet with one picture of each sprite sheet.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-ui-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-ui/2D/ui
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

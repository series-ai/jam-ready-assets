# RUN Bit8 RTS Field

Modular 8x8 micro-pixel asset pack (style `crisp-ink-1px`). Contents: 54 props, 39 effect sprites, 39 UI sheets, 4 terrain materials.

## Contents

- **54 props** (`props, terrain/`): `rim-forests`, `ramp-forests`, `bridge-forests-h`, `bridge-forests-v`, `rim-icywilderness`, `ramp-icywilderness`, `bridge-icywilderness-h`, `bridge-icywilderness-v`, `rim-hellscape`, `ramp-hellscape`, `bridge-hellscape-h`, `bridge-hellscape-v`, `rim-desolatedesert`, `ramp-desolatedesert`, `bridge-desolatedesert-h`, `bridge-desolatedesert-v`, `landing-pad`, `extraction-pad`, `ritual-ground`, `crater-small`, `crater-large`, `scorch-streak`, `ichor-splat`, `crystal-flecks`, `low-pine`, `low-oak`, `reeds`, `river-boulders`, `low-frost-pine`, `low-ice-spire`, `frozen-stump`, `tundra-cairn`, `sulfur-chimney`, `lava-pool-crack`, `low-obsidian-spire`, `charred-tree`, `ash-crater`, `scorched-ribs`, `basalt-columns`, `basalt-arch`, `low-palm`, `low-cactus`, `fossil-leviathan`, `buried-statue`, `mesa-spire`, `low-ruin-obelisk`, `ruin-arch`, `wreck-tank`, `wreck-droppod`, `fallen-trooper`, `signpost`, `mineral-blue`, `mineral-gold`, `gas-geyser`. Cells: 12x18, 12x24, 14x12, 18x14, 19x23, 20x21, 20x24, 21x22, 22x18, 22x24, 24x12, 24x25, 24x28, 25x28, 26x19, 26x20, 26x21, 26x22, 26x26, 26x28, 28x14, 28x23, 28x26, 28x27, 28x28, 30x21, 30x23, 32x23, 32x24, 36x20, 44x36, 48x40, 56x40 px. Views for each sprite: 1 or 8. 1px ink outline on 30 of 54.
- **39 effect sprites** (`fx, projectiles/`): `explosion-sm`, `explosion-lg`, `psi-burst`, `plasma-burst`, `hit-spark`, `muzzle-vanguard`, `muzzle-frontier`, `muzzle-hollow`, `muzzle-kraxen`, `muzzle-solaris`, `acid-splash`, `acid-pool`, `emp-dome`, `nova`, `heal`, `smoke-puff`, `dust-puff`, `drop-pod-landing`, `orbital-beam`, `beam-impact`, `barrage-shell`, `barrage-blast`, `strike-jet`, `dropship`, `recon-flare`, `tesla-arc`, `shield`, `warp`, `rift-portal`, `tentacle-spike`, `sun-pillar`, `shot-bullet`, `shot-plasma`, `shot-missile`, `shot-shell`, `shot-acid`, `shot-quill`, `shot-psi`, `shot-bone`. Cells: 100x80, 14x36, 18x18, 24x100, 24x24, 24x28, 24x40, 28x18, 28x28, 28x40, 30x30, 32x22, 32x32, 32x36, 32x48, 36x32, 36x36, 36x64, 38x38, 40x40, 44x28, 52x40, 52x72, 54x54, 60x64, 96x72 px. Views for each sprite: 1 or 16. 1px ink outline on 6 of 39.
- **39 UI sheets** (`ui/`): `icon-stratagem`, `icon-passive`, `icon-upgrade`, `icon-faction`, `icon-hud`, `icon-order`, `ring-sm`, `ring-md`, `ring-lg`, `ring-building`, `order-move`, `order-attack`, `rally-flag`, `waypoint`, `build-tile`, `beacon-vanguard`, `beacon-frontier`, `beacon-solaris`, `target-zone`, `cursor-default`, `cursor-move`, `cursor-attack`, `cursor-ability`, `cursor-repair`, `cursor-invalid`, `cursor-gather`, `hud-panel`, `hud-header`, `hud-minimap`, `hud-button`, `hud-icon-button`, `hud-chip`, `hud-tab`, `dial-arrow`, `hud-card`, `cooldown-wipe`, `hud-bar`, `hud-bar-fill`, `unit-bar`. Cells: 12x12, 12x8, 14x12, 18x18, 20x14, 20x20, 20x8, 24x26, 26x18, 28x28, 28x44, 30x30, 34x18, 34x22, 36x19, 40x24, 40x48, 46x32, 52x14, 52x18, 52x40, 56x42 px. Views for each sprite: 1. 1px ink outline on 36 of 39.
- **4 terrain materials** (`terrain/`): `rift-creep`, `blight-ice`, `cinder-scar`, `blight-silt`. Dual-Grid Wang-16 sheets with `material-id` ownership masks, and sheets for cliff faces, cliff shadows and ramps.

## Pack Layout (`run-pixel-pack/1`)

- `meta/pack.json` — canonical manifest, style profile, palette, and SHA-256 pixel digests.
- `meta/entities.json` — frame grid, views, clips and timing (60 Hz integer ticks) of each sprite sheet.
- `meta/terrain.json`, `meta/structures.json`, `meta/rules.json` — terrain sets, structure modules with decals, and placement rules. A list is empty when the pack does not have that part.
- `Samples/run-bit8-rts-field-preview.png` — 4x contact sheet with one picture of each sprite sheet, each terrain material.
- The PNG sheets are 8-bit indexed. A `-shadow` or `-owner` sheet is a mask, not a picture.
- The pack has no solved levels and no boot atlas.

## Provenance & License

- Schema: `run-pixel-pack/1`
- Generator: `pixel-forge@1.0.0` (recipe `run-bit8-rts-field-v1`)
- Source: https://github.com/series-ai/jam-ready-assets/tree/main/run-bit8-rts-field/2D/rts-field
- License: `LicenseRef-RUN-Repository-Supplemental-1.0` (see `License.txt`)

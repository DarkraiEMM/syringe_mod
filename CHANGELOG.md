# Changelog

## 1.27.0 — 2026-07-31

This release rebuilds the mod around an injection gun, medicine ampoules, a wearable medicine bag, and two dedicated medicine workstations.

### Added

- Added a non-stackable injection gun with self-injection, aimed projectile fire, recoil, reload, and third-person arm animations.
- Added short-press reload and a mouse-driven medicine selection wheel when holding `R`.
- Added colored needle projectiles and particle trails that match the loaded medicine.
- Added medicine ampoules that stack to 16 and can only be administered through the injection gun.
- Added conversion recipes that turn one vanilla potion into four matching ampoules while preserving potion data.
- Added a portable medicine bag with 64-item medicine stacks, `Shift+E` quick access, animated models, and optional Curios belt-slot support.
- Added redesigned medicine crafting and centrifuge mixing workstations with custom models, GUIs, recipes, and low-cost processing animations.
- Added vanilla-potion processing, Joja Cola, and four bilingual advancements.
- Added Unbreaking support for the injection gun. Its base capacity is 64 doses, with 16 additional doses per enchantment level.

### Changed

- Replaced the legacy syringe items and direct-use medicine workflow with the injection gun and ampoule system.
- Reloading now prioritizes ampoules stored in the medicine bag and safely returns the previously loaded ampoule.
- Unified ampoule colors, loaded-gun liquid colors, item presentation, workstation scale, and workstation palette.
- Updated the medicine mixing interface to a compact centrifuge layout with corrected slot positions.
- Added a mod-list logo and updated the English side-effect advancement title to the exact reversed form of vanilla's `A Furious Cocktail`: `liatkcoC suoiruF A`.

### Fixed

- Fixed aimed shots failing to consume ammunition or spawn a visible projectile.
- Fixed injection darts flying with the wrong orientation or displaying an ampoule as the projectile.
- Fixed first-person aiming pitch and horizontal alignment.
- Fixed self-injection holding the gun backwards.
- Fixed missing loaded-medicine color rendering on the injection gun.
- Fixed medicine bag inventory, held, worn, and opening-animation transforms.
- Fixed reversed workstation placement and inventory transforms.
- Fixed overlapping centrifuge-lid geometry and visible model flickering.
- Fixed oversized mixing-table screens and stale JEI/EMI category text.
- Fixed advancement title and description registration order.

### Controls

- Left click: inject yourself.
- Hold right click, then left click: fire at the aimed target.
- Tap `R`: reload the first prioritized ampoule.
- Hold `R`: open the medicine selection wheel.
- Press `V`: quick-inject using the retained quick-use behavior.
- Press `Shift+E`: open the medicine bag.

### Compatibility

- Minecraft 1.21.1
- NeoForge 21.1.228 or newer within the 21.1 series
- Java 21
- Curios 9.5+ is optional

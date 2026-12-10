# Changelog

## Unreleased (2026-11-14)

### Fixed (2026-12-05, found by a scan of effect names against the 0.10.7 game; not yet tested in game)
- Aerodynamic Flow's attacks now really build Momentum (the row used an effect name the game does not have).
- Optional Soulash Extender support (needs the Triggers and Variants plugins in Mode=active): Turbulence Field slows the target you attack, Pressure Pulse knocks it back 1 tile, Shear Reflex puts Shear on an attacker you dodge, and Shear Barrier puts Shear on an enemy that damages you. The plain game has no effect for any of these, so without the extender they still do nothing. Not yet tested in game.
- (2026-12-06) With the extender, turning Turbulence Field, Pressure Pulse, Shear Reflex or Shear Barrier off on the Skills screen (right mouse button, game 0.10.7) now also stops its extender effect.

### Added
- Custom sound effects for 13 abilities (Stable Audio, built from Noise Alchemy / Dark Fantasy Studio reference sounds; credit in the mod description). Mod combat sounds are new to Soulash 2, so please report any ability that plays no sound.
- Rare site Howling Barrens with a recruitable Shear Savant.
- Unique icon for Pierce Winds.
- Air Elemental, Air Form, Storm Elemental and Shear Cell animate.
- Optional Soulash Extender support (needs the Variants plugin in Mode=active and the MagicScaling plugin): the knockback collision damage of Gale Claw, Gust Push, Shear Nova and Updraft scales with Magic Power instead of Strength. Not yet tested in game.

### Changed
- Mod description now states that the mod was implemented with the aid of AI tools.
- The Gale Collegium now produces Books of Baromancy instead of plain Books.
- Bleed per damage brought closer to vanilla (the game's Open Wound gives 0.2 bleed stacks per point of damage): Gale Claw 0.3 (was 2); Wind Lance, Shear Nova and Air Slice 0.2 (were 1). Tooltips updated. Not yet tested in game.

### Fixed
- Storm Elemental used a missing ability; it now casts Lightning.
- Air Slice, Cyclone Grip, Inhale, Mini Tornado, Needling Winds, Tempest and Skybreaker referenced a deleted stack; they now apply Shear.
- Stacker and Damage To Stacks entries sat under effects, where the game ignores them (it reads them only from effects_keys); they are moved there, so Shear and Momentum stacks now apply (Air Slice, Cyclone Grip, Inhale, Jetstream, Mini Tornado, Needling Winds, Shear Nova, Tempest). Not yet tested in game.
- The Gale Collegium did not show up in the build list: it had no building group or minimum area, which every buildable vanilla building has. It is now listed under Military, with a minimum area of 30. Not yet tested in game.

### Removed
- Unused knockback helper abilities.

## Earlier history

- 2026-10-23: Update Baromancy hall and collegium data
- 2026-10-17: New art and icons generated via my local sd pipeline and new animations that are more fitting then just reusing the game animations
- 2026-10-12: Finally should be free of building issues
- 2026-10-08: Removed the errornously added increase effect adjust skills slightly (i want the knockback to scale with magic since force comes from the magic not the player but can't yet)
- 2026-10-07: Trainer working
- 2026-10-04: Update still needs trainers wired
- 2026-09-29: Removed stackers swapped to using bleed per damage to have damage that fully counts as bleed and can party scale from bonus damage from magic
- 2026-09-27: First release

# Release Notes 0.1.0

## High-Level Summary
This release brings major new gameplay features, canonical Super Star Trek (SST2K) mechanics, and updated ship artwork to PyTrek.

It introduces:

- Full canonical Super Star Trek (SST2K) **device damage system**:
  - Additive damage tracking, status synchronization, and `isDamaged()` checks
  - Weighted random device selection and critical-hit (`fry`) math
  - Enemy-attack critical-hit device damage and shield knockdown
  - Damaged-device gameplay restrictions across commands, weapons, movement, and shields
  - Self-inflicted and collision device damage sources (warp overspeed, phaser overheat, torpedo misfire, collisions)
- **Game save & restore (`freeze` / `frozen`)** using typed `FrozenStates` payloads and named `.trk` save files
- **Emergency starbase rescue (`call`) command** with distance-based long-range transporter probability, `LostInTransporter` outcome, and `helpCalls` tracking
- **Phaser & shield safety interlock** with 200-unit high-speed shield control, optional `NO` flag to leave shields lowered, and updated `Help.txt` documentation
- **1-based quadrant and sector coordinates (1..8)** across the galaxy, quadrants, charts, and settings
- **Updated north-pointing 3D ship artwork** for `EnterpriseD.png` and `KlingonD7.png` (512×512 RGBA), aligned rotation math, and weapon-aiming fixes
- **Canonical SST2K combat math fixes**:
  - Phaser damage and shared volley energy budget
  - Shield hit/absorption ratios (docked boost, damaged-shield bypass, mid-shield-change scaling)
  - Exact photon torpedo misfire formula (`0.36%`) and undocked torpedo decrement
  - Enemy count synchronization, read-only `Quadrant` count properties, and Game Over dialog `on_key_press` exit fix

---

## Detailed Issue List
This is a summary of all issues closed for this release (since 2026-12-14).

### pytrek
- [#176](https://github.com/hasii2011/pytrek/issues/176): Update to prevent Phasers from firing through shields (enhancement)
- [#175](https://github.com/hasii2011/pytrek/issues/175): Fix Enterprise and Klingon images (UI Usability)
- [#174](https://github.com/hasii2011/pytrek/issues/174): Refactor code based on updates (Refactor)
- [#173](https://github.com/hasii2011/pytrek/issues/173): Fix string enums (enhancement)
- [#172](https://github.com/hasii2011/pytrek/issues/172): Align BaseTorpedoMediator._computeDamage and GameEngine.computeShieldHit with SST2K
- [#171](https://github.com/hasii2011/pytrek/issues/171): Phasers do not appear inflict enough damage (bug, UI Usability)
- [#170](https://github.com/hasii2011/pytrek/issues/170): Implement self-inflicted and event device damage sources (SST2K extras) (enhancement)
- [#169](https://github.com/hasii2011/pytrek/issues/169): CommandHandler & Mediators: Enforce damaged-device restrictions in gameplay (enhancement)
- [#168](https://github.com/hasii2011/pytrek/issues/168): BaseTorpedoMediator: Wire enemy-attack critical-hit device damage and shield knockdown (enhancement)
- [#167](https://github.com/hasii2011/pytrek/issues/167): Intelligence: Implement SST2K weighted device selection and critical-hit (fry) math (enhancement)
- [#166](https://github.com/hasii2011/pytrek/issues/166): DeviceManager: Add additive damage, DeviceStatus updates, and isDamaged helper (enhancement)
- [#165](https://github.com/hasii2011/pytrek/issues/165): Implement SST2K device damage system (enhancement)
- [#164](https://github.com/hasii2011/pytrek/issues/164): 5 year old bug - andom sector roll collided with an occupied sector. (bug)
- [#161](https://github.com/hasii2011/pytrek/issues/161): Quadrant enemy count gets out of sync with GameState remainingKlingons (bug)
- [#159](https://github.com/hasii2011/pytrek/issues/159): Photon misfire rate seems high (bug, UI Usability)
- [#144](https://github.com/hasii2011/pytrek/issues/144): make the quadrant and sector based coordinates 1-based instead of 0-based (enhancement, UI Usability)
- [#111](https://github.com/hasii2011/pytrek/issues/111): Implement Call Command (enhancement)
- [#107](https://github.com/hasii2011/pytrek/issues/107): Add ability to save and restore the game state (enhancement)

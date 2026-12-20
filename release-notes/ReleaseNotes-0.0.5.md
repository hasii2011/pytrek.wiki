# Release Notes 0.0.5

## High-Level Summary
This is a major update for
- gameplay balance
- UI usability and 
- stability release for PyTrek. 

 It introduces:

- End-of-game outcome tracking (Victory, Out of Energy, Time Expired) with a modal Game Over dialog and low-resource console warnings
- Canonical Super Star Trek (SST2K) gameplay balancing across:
  - Enemy movement
  - Firing cadence
  - Warp travel costs
  - 8×8 galaxy and quadrant sizing
- Scrollable message console history, faster synchronized warp transitions, and clearer Galaxy Chart row/column and current-quadrant indicators
- Weapon animation, sprite rotation, and macOS compatibility fixes (including Arcade 3.x rotation alignment and macOS VM startup safety)

---

## Detailed Issue List
This is a summary of all issues closed for this release (since 2026-05-30).

### pytrek
- [#162](https://github.com/hasii2011/pytrek/issues/162): In-quadrant mouse click uses slow emergency impulse time instead of warp (bug)
- [#160](https://github.com/hasii2011/pytrek/issues/160): Speed up warp effect (enhancement, UI Usability)
- [#158](https://github.com/hasii2011/pytrek/issues/158): The cost of warp travel seems super expensive (bug, UI Usability)
- [#157](https://github.com/hasii2011/pytrek/issues/157): Commander move too quickly after being fired on (bug, UI Usability)
- [#155](https://github.com/hasii2011/pytrek/issues/155): Replace random-probe loops in Galaxy.getStarBaseCoordinates() and getCommanderCoordinates() with O(64) scan + choice() (Refactor)
- [#154](https://github.com/hasii2011/pytrek/issues/154): Clean up architecture problem with EventCreator (Refactor)
- [#153](https://github.com/hasii2011/pytrek/issues/153): Arcade 3.x clockwise-rotation bug (bug)
- [#152](https://github.com/hasii2011/pytrek/issues/152): Fix mypy issues and Pycharm linter issues (mypy)
- [#151](https://github.com/hasii2011/pytrek/issues/151): Photon torpedo sprite rotates in the wrong direction when fired at diagonal/vertical targets (bug)
- [#150](https://github.com/hasii2011/pytrek/issues/150): Commander attacking StarBase event does not move a Commander into the StarBase's quadrant (bug)
- [#149](https://github.com/hasii2011/pytrek/issues/149): Enemies seem to fire too fast (enhancement, UI Usability)
- [#148](https://github.com/hasii2011/pytrek/issues/148): TODO: Revisit supernova frequency (enhancement)
- [#147](https://github.com/hasii2011/pytrek/issues/147): Enemies move too frequently (bug, UI Usability)
- [#146](https://github.com/hasii2011/pytrek/issues/146): Lots bugs see the comments (bug, enhancement, UI Usability)
- [#145](https://github.com/hasii2011/pytrek/issues/145): Bug on initial move when impulse move is blocked by an obstacle (bug)
- [#143](https://github.com/hasii2011/pytrek/issues/143): Update galaxy view with row column labels (enhancement, UI Usability)
- [#142](https://github.com/hasii2011/pytrek/issues/142): In GalaxyView write the current quadrant that the enterprise is in (enhancement, UI Usability)
- [#141](https://github.com/hasii2011/pytrek/issues/141): Enemy attackers taking an inordinate amount of energy from Enterprise (enhancement, UI Usability)
- [#140](https://github.com/hasii2011/pytrek/issues/140): Not tracking end of game (enhancement, UI Usability)
- [#139](https://github.com/hasii2011/pytrek/issues/139): Future event handler error (bug)
- [#138](https://github.com/hasii2011/pytrek/issues/138): Fix startup warning: ApplePersistenceIgnoreState (UI Usability)
- [#137](https://github.com/hasii2011/pytrek/issues/137): Set both Galaxy and Quadrants back to 8x8 (UI Usability)
- [#136](https://github.com/hasii2011/pytrek/issues/136): Update dependencies (Dependency Update)
- [#135](https://github.com/hasii2011/pytrek/issues/135): Run validity check on game algorithms (enhancement, UI Usability)
- [#134](https://github.com/hasii2011/pytrek/issues/134): Generate documentation for my classes (documentation, Refactor, mypy, Infrastructure)
- [#133](https://github.com/hasii2011/pytrek/issues/133): Move Automatic has bug (bug)
- [#83](https://github.com/hasii2011/pytrek/issues/83): Implement 'infinitely' scrollable console (enhancement)
- [#29](https://github.com/hasii2011/pytrek/issues/29): Sometimes Klingon Torpedo Followers are not cleaned up (bug)

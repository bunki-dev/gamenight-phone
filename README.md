# Game Night Camera (phone page)

The page phones open to play Dodge Run with their body, as part of [Game Night](https://github.com/bunki-dev/game-night). It must be served over **https** (phones only allow the camera on secure pages).

Live at: https://bunki-dev.github.io/gamenight-phone/

## Put it online with GitHub Pages (free)
1. This repository is public, with `index.html` at the root.
2. Repository **Settings > Pages**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`, Save.
3. After a minute it's live at `https://bunki-dev.github.io/gamenight-phone/`.
4. Put that address in the TV app's `js/config.js` (`PHONE_URL`) so the TV shows it.

Tip: `https://bunki-dev.github.io/gamenight-phone/?room=ABCDE` pre-fills the room code.

## How tracking works
- Calibrate: step out of view (it learns the empty room), then stand in the middle (it learns you).
- Your silhouette is compared with the empty room ~20 times a second at low resolution.
- Step left/right = change lane, jump (feet leave the floor) = jump, squat = duck,
  both hands up for 0.7 s = the Join / Start button.
- Works best with steady light, a background that doesn't move, and your whole body in view.
- "⋯" has Swap L/R (if lanes feel backwards) and three sensitivity levels.

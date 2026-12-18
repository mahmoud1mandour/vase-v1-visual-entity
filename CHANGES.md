# Vase AR Studio — V1 (performance fix)

Same interface as before. Only the engine changed.

## Camera / AR
- The WebGL context is created XR-compatible from the start. Before, opening the camera made three.js call `makeXRCompatible()`, which on many Android phones restarts the GPU context and causes a long freeze.
- The vase appears straight away, floating in front of the camera, and glides onto the surface once one is found. Tap the screen or 📍 to fix it in place; it no longer waits for the green ring.
- Two-finger pinch scales the vase and a twist turns it. Both respond immediately, with no easing.
- The session, reference space and hit-test source are set up in parallel, and the overlay appears as soon as the camera opens.

## Painting speed
- Only the changed rectangle of the paint and bump textures is uploaded to the GPU each frame. Before, both full 1536×768 textures were uploaded on every brush frame.
- Touch moves are merged and handled once per frame instead of once per event.
- Touch-on-vase lookup uses a sliced triangle index: about 8× faster, with identical results.
- Undo snapshots are GPU canvas copies instead of `getImageData` (no read-back stall). Undo now also restores the pottery-texture bump.
- Shadows are recalculated only when the vase moves. On the normal screen, frames are drawn only when something changes, which saves battery and stops phones overheating.
- A second finger landing on the vase no longer leaves a stray paint dot.

## Loading
- `model-viewer.min.js` (≈0.9 MB, containing a second copy of three.js) is no longer loaded at start-up. It loads only if WebXR AR isn't available, when the phone is idle.
- The Scene Viewer / Quick Look export uses JPEG and is cached until you paint again.

## Visual identity: "El Nazla — A pottery village in Fayoum" (V1.1)
Same layout, buttons and features. Only the look changed, to match the El Nazla poster.
- **Colours from the poster:** title red `#bc3529`, pot orange `#e56a38`, sand gold `#f8b05e`, stone `#fed8a3`, palm green `#478144`, leaf green `#93a63f`, Nile blue `#3ab3e4` / `#0168a6`, mountain lilac `#87a5d5`, ink `#3f3c37`, paper `#faf7f0`. The 12 paint colours are now this palette.
- **Splash screen:** the poster itself (`ui/poster.jpg`, with the ministry and "Egypt" logos removed), with a terracotta progress bar.
- **Stage:** the vase stands in a watercolour Fayoum landscape (escarpment, palms, the Nile, desert sand) on warm paper grain (`ui/stage.webp`).
- **Brand:** calligraphic red "النزلة" title in Aref Ruqaa, with a letter-spaced "POTTERY STUDIO" line in Montserrat, like the poster's subtitle.
- **Tools panel:** torn watercolour-paper edge, terracotta line icons instead of emoji, red sliders and selection.
- **AR:** Nile-blue AR button and placement ring, and paper-coloured buttons and hint card over the camera.
- **Fonts are bundled** in `ui/fonts` (SIL Open Font Licence), so the look works offline and inside the APK.
- The light poster look is used everywhere, so the old automatic dark mode is gone.

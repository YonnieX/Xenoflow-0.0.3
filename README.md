# XENOFLOW 0.3 development iteration

This is an in-progress source iteration based on the supplied 0.2 project and matching APK.

## Changes in this iteration
- Reduced the settings sheet to roughly the bottom third of the display; the settings content remains internally scrollable.
- Added per-particle-group opacity and edge-softness controls, with matching WebGL vertex/shader support.
- Added group-level color distribution choices (Alternating, Random, Weighted, Gradient, Grouped) and corresponding engine selection logic.
- Added initial functional rendering controls for horizontal/vertical mirroring, radial copies, and rotation.
- Added trail persistence/opacity controls and retained the existing trail rendering pipeline.
- Added basic node hit-testing and dragging on the canvas.
- Switched Android asset loading to AndroidX WebViewAssetLoader so ES modules load from a secure appassets origin rather than file://.

## Important unfinished work
This is not a finished feature-complete release. In particular, the fractal background UI is currently an integration scaffold; the procedural fractal renderer and palette-linked background controls still need implementation. Node-specific shape/color/position editors, richer trail rendering, fully individual node controls, autonomous evolution, and robust preset migration also remain to be completed. The current Android build could not be run in this environment because Gradle 8.9 was not cached and external network access was unavailable.

## Build
Open the project in Android Studio or use the included Gradle wrapper in a network-enabled environment. The Android app now depends on `androidx.webkit:webkit:1.12.1`.


## Quick particle lifecycle pass
Each particle now receives an independent randomized lifetime when lifespan is enabled. Particles fade in and out individually, then respawn with a new position, velocity, and phase. Fade-in and fade-out durations are adjustable per particle group. Set lifespan to 0 for continuous particles without lifecycle fading.

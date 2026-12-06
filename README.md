<div align="center">

  <img src="assets/bluelily-hero.svg" alt="Bluelily, LILIUM RARA Interactive Botanical Living Bouquet" width="100%" />

  <br /><br />

  <p>
    <a href="https://bluelily.vercel.app" target="_blank">
      <img src="https://img.shields.io/badge/Live_Demo-bluelily.vercel.app-58a6ff?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Engine-Canvas_2D_Zero--GC-1b4fb8?style=for-the-badge" alt="Canvas 2D Zero-GC" />
    <img src="https://img.shields.io/badge/Vision-MediaPipe_Hands_0.4-34d399?style=for-the-badge" alt="MediaPipe Hands 0.4" />
    <img src="https://img.shields.io/badge/Build-Zero--Dependency_Static-e03b54?style=for-the-badge" alt="Zero-Dependency Static" />
  </p>

  <p>
    <a href="#controls-and-interaction">Controls</a>
    &nbsp;&middot;&nbsp;
    <a href="#architecture">Architecture</a>
    &nbsp;&middot;&nbsp;
    <a href="#how-we-built-this-with-ai">Built with AI</a>
    &nbsp;&middot;&nbsp;
    <a href="#local-setup">Local Setup</a>
  </p>

</div>

---

## Controls and interaction

<div align="center">

| Input | Gesture or Action | Botanical Response | Target Parameter |
| :--- | :--- | :--- | :--- |
| **Left hand** | Thumb-to-index pinch | Opens and closes six tepals | `bloom` (`0.0` to `1.0`) |
| **Right hand** | Thumb-to-index pinch | Scales stem and pedicels | `growth` (`0.1` to `1.0`) |
| **Either hand** | Horizontal palm sweep | Bends bouquet and pollen | `windForce` (max `1.6`) |
| **Mouse** | Horizontal cursor sweep | Fallback wind force | `pointer.vel` |
| **Left hold** | Sustain `bloom >= 0.84` (`0.35s`) | 160-petal rain sequence | `CelebrationManager` |

</div>

## Architecture

<div align="center">
  <img src="assets/bluelily-architecture.svg" alt="Bluelily Runtime Pipeline and Zero-GC Architecture" width="100%" />
</div>

<details>
<summary>Inspect Zero-GC Render &amp; Physics Subsystems</summary>

- **`js/noise.js`**: Closed-form analytic `Spring`, speed-adaptive `OneEuroFilter`, and 5-octave `OrganicNoise`.
- **`js/gesture.js`**: MediaPipe Hands `@0.4`, 42 landmark filters per hand, two-hand label calibration, and `0.22s` dropout hold.
- **`js/lily.js`**: 32-segment stem, 4 pedicels, 6 lanceolate leaves, and 11-pass tepal shading using pre-allocated `Float32Array` buffers.
- **`js/particles.js`**: Pre-rendered `5x4` `PollenSpriteAtlas` with 75 ambient and 50 burst pooled motes.
- **`js/celebration.js`**: 12 pre-rendered petal textures driving 160 falling petals across `expand`, `storm`, `reveal`, and `fade`.

</details>

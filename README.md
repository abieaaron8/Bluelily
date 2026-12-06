<div align="center">
<img src="assets/bluelily-hero.svg" alt="Bluelily, LILIUM RARA Interactive Botanical Living Bouquet" width="100%" />
<br />
  <br />
<p>
    <a href="https://bluelily.vercel.app" target="_blank">
      <img src="https://img.shields.io/badge/Live_Demo-bluelily.vercel.app-58a6ff?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Engine-Canvas_2D_Zero--GC-1b4fb8?style=for-the-badge" alt="Canvas 2D Zero-GC" />
    <img src="https://img.shields.io/badge/Vision-MediaPipe_Hands_0.4-34d399?style=for-the-badge" alt="MediaPipe Hands 0.4" />
    <img src="https://img.shields.io/badge/Build-Zero--Dependency_Static-e03b54?style=for-the-badge" alt="Zero-Dependency Static" />
  </p>
<p>
    <a href="#how-it-works">How it works</a>
    &nbsp;&middot;&nbsp;
    <a href="#architecture">Architecture</a>
    &nbsp;&middot;&nbsp;
    <a href="#module-reference">Module reference</a>
    &nbsp;&middot;&nbsp;
    <a href="#physics-and-signal-pipeline">Physics and signal math</a>
    &nbsp;&middot;&nbsp;
    <a href="#how-we-built-this-with-ai">Built with AI</a>
    &nbsp;&middot;&nbsp;
    <a href="#local-setup">Local setup</a>
  </p>
</div>
---
Bluelily (`LILIUM RARA`) is a browser-based interactive botanical bouquet built with zero build tools and zero runtime framework dependencies. A mirrored webcam feed sits behind a DPR-aware HTML5 Canvas overlay where a procedural six-tepal lily bouquet blooms, grows, sways in virtual wind, sheds golden pollen, and erupts into a 160-petal celebration rain in response to hand gestures or mouse motion.
Designed by Abie Aaron.
---
Controls and interaction
Bluelily tracks up to two hands at `1280x720` via MediaPipe Hands and falls back to horizontal pointer velocity when no hand is visible.
<div align="center">
Input	Gesture or action	Botanical response	Target parameter
Left hand	Thumb-to-index pinch (`lm[4]` to `lm[8]`)	Opens and closes all six tepals	`bloom` (`0.0` to `1.0`, rest `0.15`)
Right hand	Thumb-to-index pinch (`lm[4]` to `lm[8]`)	Scales stem height and pedicel cluster	`growth` (`0.1` to `1.0`, rest `0.45`)
Either hand	Horizontal palm sweep	Bends stem, leaves, petals, and particles	`windForce` (soft-capped at `1.6`)
Mouse fallback	Horizontal cursor sweep across canvas	Drives wind when hands are inactive	`pointer.vel`
Left hand hold	Sustain `bloom >= 0.84` for `> 0.35s`	Triggers full-bloom petal rain sequence	`CelebrationManager`
Top UI tabs	Click Sapphire Lily or Velvet Maroon	Swaps botanical and glassmorphic theme	`LILY_SPECIES`
</div>
---
How it works
Every animation frame follows one deterministic pipeline inside `InteractiveLilyApp.renderLoop` in `js/app.js`.
Frame timing. The orchestrator computes elapsed wall-clock seconds `dtSec` from `requestAnimationFrame` timestamps and clamps hitches at `0.05s` so physics behaves identically at 60 Hz, 120 Hz, and 144 Hz.
Vision and signal conditioning. `GestureTracker` in `js/gesture.js` feeds raw camera frames to `@mediapipe/hands@0.4`, filters all 21 landmarks per hand with adaptive `OneEuroFilter` instances, and computes normalized pinch ratios plus palm horizontal velocity.
Self-calibrating handedness and dropout smoothing. When two hands appear, `assignSlots` sorts them by horizontal palm position to identify the user's physical left and right hands and casts votes to verify MediaPipe's mirrored labels. When a hand leaves the frame, `HandSlot` holds the last pinch for `0.22s` before decaying exponentially (`tau = 0.9s`) back toward the resting bouquet pose (`bloom: 0.15`, `growth: 0.45`).
Closed-form spring integration. Three analytic `Spring` instances in `js/noise.js` smooth `bloom`, `growth`, and `wind` without numerical instability. `bloom` (`omega = 7.5, zeta = 1.0`) and `growth` (`omega = 4.5, zeta = 1.0`) are critically damped for zero overshoot, while `wind` (`omega = 5.5, zeta = 0.62`) is underdamped so the bouquet sways past equilibrium and settles naturally.
Procedural zero-GC rendering. `LilyRenderer` in `js/lily.js` draws the 32-segment main stem, 6 lanceolate leaves, 4 branching pedicels (2 companion blossoms and 2 buds), and the centerpiece six-tepal flower using pre-allocated `Float32Array` buffers and direct canvas path calls.
Sprite-atlas pollen emission. When `bloom > 0.2` and either bloom velocity exceeds `0.48` units/s or `|totalWind| > 0.25`, `InteractiveLilyApp` accumulates a frame-rate-independent pollen budget (`45` puffs/s) and emits sparkles from the main flower tip using `ParticleSystem` in `js/particles.js`.
Full-bloom celebration state machine. Holding `bloom >= 0.84` for `0.35s` shifts `CelebrationManager` in `js/celebration.js` from `idle` through `expand`, `storm`, `reveal` (18 seconds of 160 cascading silk petals), and `fade`, before smoothly restoring the stems.
---
Architecture
<div align="center">
  <img src="assets/bluelily-architecture.svg" alt="Bluelily Runtime Pipeline and Zero-GC Architecture" width="100%" />
</div>
<details>
<summary>View Mermaid component graph and script load order</summary>
Scripts are loaded in dependency order in `index.html` without a bundler and expose clean classes on `window`:
```mermaid
flowchart LR
    V[Webcam Video #webcam] --> MP[MediaPipe Hands 0.4]
    MP --> GT[GestureTracker js/gesture.js]
    N[Noise, Spring, OneEuroFilter js/noise.js] --> GT
    N --> APP[InteractiveLilyApp js/app.js]
    N --> LR[LilyRenderer js/lily.js]
    SP[LILY_SPECIES js/species.js] --> UI[UIManager js/ui.js]
    SP --> LR
    SP --> PS[ParticleSystem js/particles.js]
    SP --> CM[CelebrationManager js/celebration.js]
    GT --> APP
    UI --> APP
    APP --> LR
    APP --> PS
    APP --> CM
    LR --> C[DPR Canvas Overlay #canvas]
    PS --> C
    CM --> C
```
</details>
---
Module reference
`index.html` and `style.css`
`index.html` stacks four full-viewport layers inside `.container`:
`#webcam` (`z-index: 1`) renders the mirrored live camera stream (`transform: scaleX(-1)`) with subtle contrast and saturation tuning.
`#canvas` (`z-index: 2`) renders all procedural botanical visuals, mirrored to align with the video feed.
`.vignette` (`z-index: 3`) applies a radial dark-blue vignette from `transparent` at 40% to `rgba(2, 4, 12, 0.82)` at the edges.
`.app-header`, `.instructions-pill`, and `.creator-signature` (`z-index: 10`) render the glassmorphic HUD (`backdrop-filter: blur(18px)`), species switcher tabs, tracking status indicator, and bottom-right credit.
`style.css` drives dynamic theming through four CSS custom properties (`--theme-accent`, `--theme-glow`, `--theme-border`, `--theme-bg-tint`) and adapts layout padding under `@media (max-width: 768px)`.
`js/noise.js`
`js/noise.js` provides the mathematical foundation shared across tracking, animation, and rendering:
`OrganicNoise` generates 16 seeded channels of five-harmonic sine noise in `get(t, channel)` and 2D flutter via `get2D(x, y, channel)`.
`MathUtils` implements `clamp`, `lerp`, `smoothstep`, and `easeOutCubic`.
`Spring` solves the second-order damped harmonic oscillator analytically in closed form for both critically damped (`zeta >= 0.9999`) and underdamped (`zeta < 0.9999`) regimes, guaranteeing identical motion regardless of refresh rate or dropped frames.
`OneEuroFilter` implements the speed-adaptive low-pass filter (Casiez, Roussel, and Vogel, CHI 2012) where the cutoff frequency `minCutoff + beta * |dx|` rises during rapid hand motion to minimize lag and drops near rest to suppress landmark jitter.
`js/gesture.js`
`js/gesture.js` wraps `@mediapipe/hands@0.4` and `@mediapipe/camera_utils@0.3` inside `GestureTracker` and `HandSlot`:
Landmark smoothing. Each `HandSlot` maintains 42 `OneEuroFilter` instances (`x` and `y` for 21 landmarks, `minCutoff: 1.4, beta: 10.0`) plus a dedicated `pinchFilter` (`minCutoff: 1.8, beta: 2.5`).
Normalized pinch measurement. `measurePinch()` divides thumb-to-index tip distance (`lm[4]` to `lm[8]`) by palm scale (`lm[9]` to `lm[0]`), rejecting degenerate detections below `0.01`, and maps the ratio via `clamp((dist / ref - 0.15) * 1.6, 0, 1)`.
Slot continuity and label calibration. Because MediaPipe assumes a selfie-mirrored image while receiving raw frames, `swapLabels` defaults to `true`. Whenever two hands are visible, `learnLabelOrientation` compares geometric palm order against reported labels and locks calibration after `8` votes. Single-hand detections match against recent palm coordinates within `continuityRadius: 0.18` over `continuityWindow: 0.5s`.
Tanh wind saturation. Horizontal velocity across `PALM_IDS` (`[0, 5, 9, 13, 17]`) passes through an exponential low-pass filter (`velocityTau: 0.09s`), a `0.05` deadzone, and `W.max * Math.tanh((windRaw * W.gain) / W.max)` so two moving hands cannot produce unrealistic wind spikes.
Pointer fallback and fingertip aura. `initPointerFallback` feeds mouse horizontal velocity through the exact same wind model when hands are inactive. `drawHandOverlays` paints soft `14px` radial gradients on thumb and index tips using `screen` blending with smooth fade-in (`0.18s`) and fade-out (`0.08s` to `0.35s`).
`js/species.js`
`js/species.js` defines `LILY_SPECIES` with two complete botanical specimens:
`blue` (Sapphire Celestial Lily, Lilium Caeruleum Rara): midnight indigo base (`#08142e`), royal cobalt midtones (`#1b4fb8`), luminous azure (`#3578e5`), cyan-blue speculars (`#8bc2ff`), mint-celadon nectar glands (`#6ae0a6`), and amber-bronze anthers (`#c97712`).
`maroon` (Velvet Obsidian Lily, Lilium Tenebris Velvet): black-cherry base (`#180408`), rich crimson (`#6b1325`), garnet red (`#a31f38`), rose-silk speculars (`#e85875`), golden-olive nectar glow (`#755832`), and rustic bronze anthers (`#8c4210`).
`js/lily.js`
`js/lily.js` houses `LilyRenderer`, `LilyRng`, and `LilyColor`. It renders an entire multi-blossom lily bouquet without per-frame heap allocations.
<details>
<summary>Deep dive: zero-GC pools, deterministic anatomy, and 11-pass petal shading</summary>
Pre-allocated memory pools.
`stemPointsPool`: 33 point objects reused by `drawStem` for the 32-segment spine.
`pedicelPool`: 4 branch descriptors reused by `buildClusterPedicels` for two companion blossoms (`scale: 0.78` and `0.65`, `bloomFactor: 0.92` and `0.82`) and two buds (`scale: 0.56` and `0.46`).
`scr`: typed `Float32Array` buffers (`xs`, `ys`, `nx`, `ny`, `wl`, `wr`, `psi` of length 24 and `px`, `py` of length 48) shared across every petal station pass.
`unitLeafPath` and `unitVeinPath`: two unit-scale `Path2D` instances transformed per leaf across 6 alternating stem nodes (`[0.15, 0.28, 0.42, 0.58, 0.72, 0.84]`).
Deterministic per-flower variation. `LilyRng.create` uses a 32-bit seeded PRNG (`0x9E3779B1 ^ (variant * 7919 + 13)`) so each flower head keeps consistent organic asymmetry, wave harmonics, knots, blemishes, and 20 to 34 clustered papillae freckles across frames.
Dual-spring tepal choreography. Each of the six tepals in `LILY_PETAL_TEMPLATES` (3 outer, 3 inner) has an individual `sBase` spring (`omega: 5.4..7.0, zeta: 1.0`) and `sTip` spring (`omega: 8.0..10.4, zeta: 0.66..0.74`) driven by quintic `openCurve` targets with staggered `delay` values so outer tepals unfurl ahead of inner tepals.
11-pass petal shader (`drawSoftPetal`).
Pass A: Soft contact shadow behind inner tepals.
Pass B: 5-stop longitudinal body gradient (`deep` -> `shadow` -> `mid` -> `bright` -> `tip`) traced directly onto `ctx` without `Path2D` churn.
Pass C: Clipped calyx green tint that fades out as `pb` opens.
Pass D: Subsurface scattering strokes and tip glow gradient.
Pass E: Radial throat pigment cloud and longitudinal nectar furrow.
Pass F: Midrib shadow and specular center ridge.
Pass G: Four secondary veins and asymmetric fold crease (level-of-detail gated by `maxPetalLength >= 80`).
Pass H: Three-tier elliptical papillae freckles with directional catch lights, golden pollen specks, and subtle blemishes (`drawFreckles`).
Pass I: Cross-petal directional lighting gradient computed from `LILY_LIGHT_ANGLE = -0.75`.
Pass J: Screen-blended silk sheen offset toward the lit side.
Pass K: Fine `0.9px` rim stroke (`colors.rim`).
Reproductive core (`drawSoftReproductiveCore`). Draws one central arching pistil tipped with a 3-lobed stigma and dewdrop glint, surrounded by 6 curved filaments bearing rounded-rectangle anthers dusted in pollen.
</details>
`js/particles.js`
`js/particles.js` implements `PollenSpriteAtlas`, `PollenParticle`, and `ParticleSystem`:
`PollenSpriteAtlas` pre-renders a `5x4` offscreen canvas sprite sheet per species (`48x48` pixel cells) covering 5 hue offsets (`-10` to `+10`) across 4 combinations (pollen grain vs. ambient mote, normal vs. white specular core). This removes per-frame `ctx.shadowBlur` calls and HSL string allocations.
`ParticleSystem` manages fixed pools of `75` ambient drift motes and `50` burst pollen particles using O(1) swap-remove recycling.
`js/celebration.js`
`js/celebration.js` implements `LilyPetalAtlas`, `LargeLilyPetal`, and `CelebrationManager`:
`LilyPetalAtlas` pre-renders 12 silk-shaded petal variants per species onto offscreen canvases (`baseLen: 80`, `baseWid: 32` with per-variant scaling, specular ellipse, and midrib vein).
`CelebrationManager` drives `160` `LargeLilyPetal` instances with pseudo-3D `cos(flip)` width scaling, rotation, horizontal sway, and wind drift across a four-stage state machine (`expand` -> `storm` -> `reveal` for `18.0s` -> `fade`).
`js/ui.js` and `js/app.js`
`UIManager` in `js/ui.js` manages species tab selection, updates the root CSS theme tokens, updates the status dot (`searching` vs. `active`), and collapses `.instructions-pill` after `9000ms` (with click-to-toggle and hover restore). It also exposes `updateMetrics(bloom, growth, wind)` hooks if telemetry bars are added to the DOM.
`InteractiveLilyApp` in `js/app.js` owns the main `requestAnimationFrame` loop, caps `devicePixelRatio` at `maxDpr: 2`, watches display zoom/DPI changes via `matchMedia`, reuses a single `renderState` object each frame, and coordinates all subsystems.
---
How we built this with AI
Bluelily was engineered through an iterative, multi-phase AI workflow rather than a single monolithic prompt. Both the source file headers and the project's `.agents/skills/` configuration (`skills-lock.json`) document how the architecture evolved.
1. Multi-phase optimization progression
Inspection of the module headers shows four distinct engineering passes that transformed an initial prototype into a smooth high-refresh-rate canvas experience:
<details>
<summary>Breakdown of the four engineering phases visible in the codebase</summary>
Phase 1: Particle sprite atlas and pooling (`js/particles.js`). Per-frame `ctx.shadowBlur` and dynamic `hsla()` string formatting on 125 particles created GPU and GC overhead. AI refactoring replaced live blur draws with a pre-rendered `5x4` offscreen `PollenSpriteAtlas` and fixed-size ambient (`75`) and burst (`50`) object pools using swap-remove recycling.
Phase 2: Signal conditioning and closed-form physics (`js/noise.js`, `js/gesture.js`, `js/celebration.js`). Frame-rate-dependent `lerp` smoothing and raw webcam landmark jitter were replaced by analytic damped `Spring` solvers, per-landmark `OneEuroFilter` tracking, self-calibrating two-hand geometry voting, hold-and-decay dropout handling, and a 12-variant pre-rendered `LilyPetalAtlas` for 160-petal celebration rain.
Phase 3: Zero-GC procedural botanical renderer (`js/lily.js`). `Path2D` heap allocations and temporary per-frame point arrays were eliminated by moving to typed `Float32Array` scratch buffers (`scr`), direct canvas path tracing (`tracePetalOutline`, `traceOffsetPath`), pre-allocated stem and pedicel pools, seeded deterministic flower anatomy (`LilyRng`), and cached HSL color palettes (`LilyColor`).
Phase 4: Zero-GC orchestrator and DPR batching (`js/app.js`). The main loop was refactored to reuse a single `renderState` object and bound `requestAnimationFrame` callback (`0` closure allocations per frame), batch resize operations once per frame, track live DPI changes via `matchMedia`, and drive all motion from clamped wall-clock `dtSec`.
</details>
2. AI agent skills and tooling (`skills-lock.json`)
The repository includes 35 modular AI skills under `.agents/skills/` tracked in `skills-lock.json`. These skills guided specialized passes across the project:
Visual craft and UI polish. `taste-skill`, `design-engineering`, and `frontend-design` shaped the dark obsidian canvas palette, `Cinzel` and `Playfair Display` typography, glassmorphic backdrop blur header, auto-collapsing whisper pill, and dual-species theme tokens.
Cross-model planning and adversarial review. `three-brain`, `codex-review`, `grill-me-codex`, and `roast` support multi-model architecture critique, edge-case hunting (such as camera dropout, handedness swaps, and high-DPI scaling), and plan verification before edits.
Documentation and browser verification. `clarity` enforces evidence-backed technical documentation without AI filler, while `playwright` and `browser-harness` support automated headless verification against the local server.
3. Human-AI division of work
Human creative direction. Defined the aesthetic concept (celestial sapphire and velvet obsidian lilies over a mirrored webcam stage), gesture-to-botanical mappings, full-bloom celebration behavior, and minimalist glassmorphic presentation.
AI engineering execution. Formulated the mathematical primitives (`OneEuroFilter`, closed-form `Spring`, quintic `openCurve`, seeded `LilyRng`), structured the modular ES5/ES6 global namespace so the app runs with zero bundler, and executed the multi-phase zero-GC profiling refactors.
---
Local setup
Bluelily has no build step or runtime `npm` dependencies. It requires a local HTTP server (or HTTPS) so browsers grant webcam access.
```bash
# 1. Clone the repository
git clone https://github.com/abieaaron/Bluelily.git
cd Bluelily

# 2. Start the static server on port 8080
npm start
```
Open `http://localhost:8080` in a Chromium, Firefox, or Safari browser and allow camera permissions when prompted. A VS Code Chrome launch configuration is also included in `.vscode/launch.json`.
---
Project structure
```text
Bluelily/
├── index.html                    # Viewport layers, fonts, MediaPipe CDNs, script order
├── style.css                     # Glassmorphic HUD, CSS theme tokens, responsive rules
├── package.json                  # Local static server scripts (npx serve . -l 8080)
├── githubreadme.html             # Interactive HTML showcase + GitHub-safe README exporter
├── assets/
│   ├── bluelily-hero.svg         # Animated SVG hero banner
│   └── bluelily-architecture.svg # Animated SVG runtime pipeline diagram
└── js/
    ├── noise.js                  # OrganicNoise, MathUtils, closed-form Spring, OneEuroFilter
    ├── species.js                # LILY_SPECIES palettes for Blue & Maroon variants
    ├── particles.js              # PollenSpriteAtlas (5x4) and pooled ParticleSystem
    ├── gesture.js                # MediaPipe Hands, HandSlot calibration, pointer fallback
    ├── lily.js                   # Zero-GC LilyRenderer, 11-pass petal shading, core & buds
    ├── celebration.js            # LilyPetalAtlas (12x) and 160-petal CelebrationManager
    ├── ui.js                     # UIManager for species tabs, theme variables, status badge
    └── app.js                    # InteractiveLilyApp rAF loop, springs, DPR management
```

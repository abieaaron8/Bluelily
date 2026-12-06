<div align="center">

  <a href="https://bluelily.vercel.app" target="_blank">
    <img src="assets/bluelily-hero.svg" alt="Bluelily, LILIUM RARA Interactive Botanical Living Bouquet" width="100%" />
  </a>

  <br />
  <br />

  <p>
    <a href="https://bluelily.vercel.app" target="_blank">
      <img src="https://img.shields.io/badge/Live_Demo-bluelily.vercel.app-58a6ff?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Engine-Canvas_2D_Zero--GC-1b4fb8?style=for-the-badge" alt="Canvas 2D Zero-GC" />
    <img src="https://img.shields.io/badge/Vision-MediaPipe_Hands_0.4-34d399?style=for-the-badge" alt="MediaPipe Hands 0.4" />
    <img src="https://img.shields.io/badge/Physics-Closed--Form_Springs-ffc129?style=for-the-badge" alt="Closed-Form Springs" />
    <img src="https://img.shields.io/badge/Build-Zero--Dependency_Static-e03b54?style=for-the-badge" alt="Zero-Dependency Static" />
  </p>

  <p>
    <a href="#controls-and-physics">Controls</a>
    &nbsp;&middot;&nbsp;
    <a href="#architecture">Architecture</a>
    &nbsp;&middot;&nbsp;
    <a href="#module-internals">Modules</a>
    &nbsp;&middot;&nbsp;
    <a href="#built-with-ai">Built with AI</a>
    &nbsp;&middot;&nbsp;
    <a href="#quick-start">Quick Start</a>
  </p>

  <img src="assets/bluelily-divider.svg" alt="" width="100%" />

</div>

<p align="center">
  <strong>Bluelily (<code>LILIUM RARA</code>)</strong> is a zero-build interactive botanical bouquet powered by webcam hand gestures, speed-adaptive One Euro landmark filtering, analytic closed-form springs, and a zero-allocation Canvas 2D renderer. Designed by <strong>Abie Aaron</strong>.
</p>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>Sapphire Celestial Lily</h3>
      <p><em>Lilium Caeruleum Rara</em> (<code>#58a6ff</code>)</p>
      <ul>
        <li>Midnight indigo petal bases (<code>#08142e</code>) to luminous azure tips (<code>#3578e5</code>) and cyan speculars (<code>#8bc2ff</code>).</li>
        <li>Mint-celadon nectar furrows (<code>#6ae0a6</code>) with amber-bronze anthers (<code>#c97712</code>).</li>
        <li>Synchronizes root CSS tokens across the glassmorphic header and whisper pill.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Velvet Obsidian Lily</h3>
      <p><em>Lilium Tenebris Velvet</em> (<code>#e03b54</code>)</p>
      <ul>
        <li>Black-cherry bases (<code>#180408</code>) through rich crimson (<code>#6b1325</code>) and rose-silk rims (<code>#ff9cb0</code>).</li>
        <li>Golden-olive nectar glow (<code>#755832</code>) and deep ruby pistil styling (<code>#6d1323</code>).</li>
        <li>Switches live via <code>UIManager.selectSpecies</code> without resetting bouquet springs.</li>
      </ul>
    </td>
  </tr>
</table>

<h2 id="controls-and-physics">Controls and physics</h2>

<div align="center">
  <img src="assets/bluelily-physics.svg" alt="Bluelily Closed-Form Springs and Gesture Telemetry" width="100%" />
</div>

<br />

<div align="center">
  <table width="100%">
    <thead>
      <tr>
        <th align="left">Input</th>
        <th align="left">Gesture or Action</th>
        <th align="left">Botanical Response</th>
        <th align="left">Runtime Parameter</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><kbd>Left Hand</kbd></td>
        <td>Thumb-to-index pinch (<code>lm[4]</code> to <code>lm[8]</code>)</td>
        <td>Unfurls 3 outer tepals then 3 inner tepals</td>
        <td><code>bloom</code> (<code>0.0</code> to <code>1.0</code>, rest <code>0.15</code>)</td>
      </tr>
      <tr>
        <td><kbd>Right Hand</kbd></td>
        <td>Thumb-to-index pinch (<code>lm[4]</code> to <code>lm[8]</code>)</td>
        <td>Scales 32-segment stem, 6 leaves, and 4 pedicels</td>
        <td><code>growth</code> (<code>0.1</code> to <code>1.0</code>, rest <code>0.45</code>)</td>
      </tr>
      <tr>
        <td><kbd>Palm Sweep</kbd></td>
        <td>Horizontal motion across <code>PALM_IDS</code></td>
        <td>Sways stems, leaves, petals, and pollen motes</td>
        <td><code>windForce</code> (<code>tanh</code> cap <code>1.6</code>)</td>
      </tr>
      <tr>
        <td><kbd>Mouse</kbd></td>
        <td>Horizontal cursor sweep (hands inactive)</td>
        <td>Drives identical velocity-based wind physics</td>
        <td><code>pointer.vel</code></td>
      </tr>
      <tr>
        <td><kbd>Full Bloom Hold</kbd></td>
        <td>Sustain <code>bloom &gt;= 0.84</code> for <code>&gt; 0.35s</code></td>
        <td>Radial flash and 18s shower of 160 silk petals</td>
        <td><code>CelebrationManager</code></td>
      </tr>
      <tr>
        <td><kbd>Species Tabs</kbd></td>
        <td>Click <strong>Sapphire Lily</strong> or <strong>Velvet Maroon</strong></td>
        <td>Swaps botanical gradients and CSS HUD theme</td>
        <td><code>LILY_SPECIES</code></td>
      </tr>
    </tbody>
  </table>
</div>

<div align="center">
  <img src="assets/bluelily-divider.svg" alt="" width="100%" />
</div>

<h2 id="architecture">Architecture</h2>

<div align="center">
  <img src="assets/bluelily-architecture.svg" alt="Bluelily Runtime Pipeline and Zero-GC Architecture" width="100%" />
</div>

<details>
<summary><strong>View Mermaid data-flow graph</strong></summary>

```mermaid
flowchart LR
    V[Webcam 1280x720 #webcam] --> MP[MediaPipe Hands 0.4]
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

<h2 id="module-internals">Module internals</h2>

<details open>
  <summary><strong><code>js/lily.js</code> &middot; Zero-GC Procedural Botanical Renderer (1,233 lines)</strong></summary>
  <ul>
    <li><strong>Pre-allocated pools:</strong> <code>stemPointsPool</code> (33 stem spine points), <code>pedicelPool</code> (4 branches: 2 companion blossoms at <code>0.78</code> and <code>0.65</code> scale plus 2 buds at <code>0.56</code> and <code>0.46</code> scale), and typed <code>Float32Array</code> scratch arrays (<code>scr</code>, length 24) with direct canvas path tracing and zero per-frame <code>Path2D</code> allocations.</li>
    <li><strong>Seeded deterministic anatomy:</strong> <code>LilyRng.create</code> uses seed <code>0x9E3779B1 ^ (variant * 7919 + 13)</code> so each flower retains stable tepal waves, knots, blemishes, and 20 to 34 clustered papillae freckles across frames.</li>
    <li><strong>Dual-spring choreography:</strong> Each of the 6 tepals owns a critically damped <code>sBase</code> spring and an underdamped <code>sTip</code> spring driven by quintic <code>openCurve</code> targets with staggered delays.</li>
    <li><strong>11-pass petal shading:</strong> Contact shadow, 5-stop body gradient, clipped calyx green, subsurface scattering, throat cloud and nectar furrow, midrib furrow, secondary veins and fold crease, 3-tier freckles, directional lighting, screen sheen, and <code>0.9px</code> rim stroke.</li>
  </ul>
</details>

<details>
  <summary><strong><code>js/gesture.js</code> &amp; <code>js/noise.js</code> &middot; Signal Conditioning and Closed-Form Springs</strong></summary>
  <ul>
    <li><strong>One Euro filtering:</strong> Each <code>HandSlot</code> filters all 21 landmarks with 42 <code>OneEuroFilter</code> instances (<code>minCutoff: 1.4, beta: 10.0</code>) plus a dedicated <code>pinchFilter</code> (<code>minCutoff: 1.8, beta: 2.5</code>).</li>
    <li><strong>Self-calibrating handedness:</strong> Two-hand geometric sorting assigns physical left and right slots and casts votes (<code>&gt;= 8</code> frames) to verify MediaPipe's mirrored label orientation.</li>
    <li><strong>Dropout smoothing:</strong> Holds last pinch for <code>0.22s</code> after hand loss before decaying exponentially (<code>decayTau: 0.9s</code>) toward rest (<code>bloom: 0.15</code>, <code>growth: 0.45</code>).</li>
    <li><strong>Exact analytic springs:</strong> <code>Spring</code> solves critically damped and underdamped oscillators in closed form so motion is identical across 60 Hz, 120 Hz, and 144 Hz displays.</li>
  </ul>
</details>

<details>
  <summary><strong><code>js/particles.js</code> &amp; <code>js/celebration.js</code> &middot; Offscreen Sprite Atlases</strong></summary>
  <ul>
    <li><strong><code>PollenSpriteAtlas</code>:</strong> Pre-renders a <code>5x4</code> offscreen canvas grid (<code>48x48</code> pixel cells) covering 5 hue offsets and specular states to eliminate per-frame <code>shadowBlur</code> overhead across 75 ambient motes and 50 swap-removed burst grains.</li>
    <li><strong><code>LilyPetalAtlas</code>:</strong> Pre-renders 12 silk-shaded petal textures per species for <code>CelebrationManager</code>, animating 160 falling petals with <code>cos(flip)</code> perspective scaling across <code>expand</code>, <code>storm</code>, <code>reveal</code> (<code>18.0s</code>), and <code>fade</code>.</li>
  </ul>
</details>

<details>
  <summary><strong><code>js/app.js</code>, <code>js/ui.js</code>, <code>index.html</code> &amp; <code>style.css</code> &middot; Orchestrator and Glassmorphic HUD</strong></summary>
  <ul>
    <li><strong>DPR-aware render loop:</strong> <code>InteractiveLilyApp</code> caps backing-store DPR at <code>maxDpr: 2</code>, listens for live zoom or monitor DPI changes via <code>matchMedia</code>, clamps frame delta at <code>0.05s</code>, and reuses one <code>renderState</code> object per frame.</li>
    <li><strong>Pollen emission budget:</strong> Emits up to <code>45</code> puffs/sec from the main flower tip when <code>bloom &gt; 0.2</code> and either bloom speed exceeds <code>0.48</code> units/s or <code>|totalWind| &gt; 0.25</code>.</li>
    <li><strong>HUD lifecycle:</strong> <code>UIManager</code> drives species tabs, tracking status badges, and auto-collapses the bottom instruction pill after <code>9000ms</code>.</li>
  </ul>
</details>

<div align="center">
  <img src="assets/bluelily-divider.svg" alt="" width="100%" />
</div>

<h2 id="built-with-ai">How we built this with AI</h2>

<p>
  Bluelily evolved through four iterative AI engineering passes documented in the module headers, backed by 35 modular skills in <code>.agents/skills/</code> and <code>skills-lock.json</code>.
</p>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4>Phase 1 &middot; Particle Atlas &amp; Pooling</h4>
      <p>Replaced live <code>shadowBlur</code> draws and per-frame HSL string formatting in <code>js/particles.js</code> with a pre-rendered <code>5x4</code> <code>PollenSpriteAtlas</code> and fixed 75/50 object pools.</p>
    </td>
    <td width="50%" valign="top">
      <h4>Phase 2 &middot; Analytic Springs &amp; Filters</h4>
      <p>Replaced frame-dependent lerps with closed-form <code>Spring</code> math, <code>OneEuroFilter</code> landmark smoothing, and 12 pre-rendered celebration petal textures.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Phase 3 &middot; Zero-GC Botanical Renderer</h4>
      <p>Eliminated <code>Path2D</code> heap churn in <code>js/lily.js</code> using typed <code>Float32Array</code> scratch buffers, pooled stems/pedicels, and cached HSL species palettes.</p>
    </td>
    <td width="50%" valign="top">
      <h4>Phase 4 &middot; State-Batched Loop &amp; Skills</h4>
      <p>Removed per-frame closures in <code>js/app.js</code> and guided UI, review, and docs with <code>taste-skill</code>, <code>design-engineering</code>, <code>three-brain</code>, <code>codex-review</code>, and <code>clarity</code>.</p>
    </td>
  </tr>
</table>

<h2 id="quick-start">Quick start</h2>

```bash
git clone https://github.com/abieaaron/Bluelily.git
cd Bluelily
npm start
```

<p>Open <code>http://localhost:8080</code> in a modern browser and grant webcam permissions (a local HTTP server or HTTPS is required for <code>getUserMedia</code>).</p>

<details>
  <summary><strong>Project file structure</strong></summary>

<pre><code>Bluelily/
├── index.html                    # Mirrored #webcam, #canvas, MediaPipe CDNs, script load order
├── style.css                     # Obsidian glassmorphic HUD, CSS theme tokens, responsive rules
├── package.json                  # Static dev server script (npx serve . -l 8080)
├── assets/
│   ├── bluelily-hero.svg         # Animated SVG hero banner
│   ├── bluelily-architecture.svg # Animated SVG runtime pipeline diagram
│   ├── bluelily-physics.svg      # Animated SVG spring and telemetry cards
│   └── bluelily-divider.svg      # Animated SVG botanical horizon divider
└── js/
    ├── noise.js                  # OrganicNoise, MathUtils, closed-form Spring, OneEuroFilter
    ├── species.js                # LILY_SPECIES tokens for Blue and Maroon variants
    ├── particles.js              # PollenSpriteAtlas (5x4) and pooled ParticleSystem
    ├── gesture.js                # MediaPipe Hands, HandSlot calibration, pointer fallback
    ├── lily.js                   # Zero-GC LilyRenderer, 11-pass petal shader, core &amp; buds
    ├── celebration.js            # LilyPetalAtlas (12x) and 160-petal CelebrationManager
    ├── ui.js                     # UIManager for species tabs, theme variables, status badge
    └── app.js                    # InteractiveLilyApp rAF loop, springs, DPR scaling
</code></pre>

</details>

<div align="center">

  <img src="assets/hero.gif" alt="Bluelily demo" width="100%" />

  <h1>Bluelily</h1>

  <p><strong>A cinematic interactive lily garden powered by webcam gestures.</strong></p>

  <p>
    Real-time hand tracking, procedural Canvas rendering, ambient particle motion,
    and a full-bloom celebration sequence in a static-site friendly experience.
  </p>

  <p>
    <a href="https://bluelily.vercel.app" target="_blank">Live Demo</a>
    ·
    <a href="#features">Features</a>
    ·
    <a href="#how-it-works">How it Works</a>
    ·
    <a href="#architecture">Architecture</a>
  </p>

</div>

---

## Features

- Real-time webcam interaction
- Hand gesture tracking with MediaPipe Hands
- Left pinch to bloom the flower
- Right pinch to grow the stem and bouquet
- Horizontal hand motion to create wind and sway
- Procedural lily rendering in Canvas 2D
- Ambient pollen and particle effects
- Celebration sequence on full bloom
- Modular front-end architecture
- Static-site friendly, no backend required

## Controls

- Allow camera access to start
- Left hand pinch: bloom
- Right hand pinch: grow
- Move hand horizontally: wind
- Switch species using the top UI tabs

## How It Works

1. The webcam provides a live mirrored video feed.
2. MediaPipe Hands detects up to two hands in real time.
3. Gesture logic converts hand motion into bloom, growth, and wind targets.
4. Spring physics smooths the motion so the flower reacts naturally.
5. The lily renderer draws the stem, leaves, petals, and flower core on a canvas overlay.
6. Particle effects add pollen and atmosphere.
7. When the flower reaches full bloom, the celebration sequence begins.

## Architecture

```mermaid
flowchart TD
    A[Webcam] --> B[MediaPipe Hands]
    B --> C[GestureTracker]
    C --> D[Smoothed Targets]
    D --> E[App Orchestrator]
    E --> F[LilyRenderer]
    E --> G[ParticleSystem]
    E --> H[CelebrationManager]
    F --> I[HTML5 Canvas Overlay]
    G --> I
    H --> I

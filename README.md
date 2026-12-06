<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bluelily — GitHub README Showcase &amp; Exporter</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&family=Playfair+Display:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-void: #020409;
            --bg-surface: rgba(10, 16, 28, 0.72);
            --bg-surface-strong: rgba(12, 20, 36, 0.88);
            --theme-accent: #58a6ff;
            --theme-accent-soft: #8bc2ff;
            --theme-glow: rgba(88, 166, 255, 0.35);
            --theme-border: rgba(88, 166, 255, 0.25);
            --theme-tint: rgba(12, 24, 48, 0.72);
            --text-primary: #f8fafc;
            --text-secondary: rgba(220, 232, 255, 0.76);
            --text-muted: rgba(180, 202, 240, 0.52);
            --mint: #34d399;
            --gold: #ffc129;
            --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            --font-serif: 'Cinzel', Georgia, serif;
            --font-script: 'Playfair Display', Georgia, serif;
            --font-mono: 'JetBrains Mono', Consolas, monospace;
        }

        body.theme-maroon {
            --theme-accent: #e03b54;
            --theme-accent-soft: #ff9cb0;
            --theme-glow: rgba(224, 59, 84, 0.38);
            --theme-border: rgba(224, 59, 84, 0.3);
            --theme-tint: rgba(42, 10, 20, 0.72);
        }

        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background: var(--bg-void);
            color: var(--text-primary);
            font-family: var(--font-sans);
            line-height: 1.65;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        /* Ambient particle canvas */
        #bg-pollen {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: none;
        }

        /* Radial ambient backdrop */
        .ambient-aura {
            position: fixed;
            inset: 0;
            z-index: 0;
            pointer-events: none;
            background:
                radial-gradient(circle at 82% 14%, var(--theme-glow), transparent 42%),
                radial-gradient(circle at 12% 78%, rgba(52, 211, 153, 0.10), transparent 38%);
            transition: background 0.5s ease;
        }

        /* Floating Top Utility Bar */
        .topbar {
            position: sticky;
            top: 16px;
            z-index: 40;
            max-width: 1120px;
            margin: 16px auto 0;
            padding: 10px 18px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
            background: rgba(8, 13, 24, 0.78);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid var(--theme-border);
            border-radius: 999px;
            box-shadow: 0 12px 36px rgba(0, 0, 0, 0.45), 0 0 22px var(--theme-glow);
            transition: border-color 0.4s ease, box-shadow 0.4s ease;
        }

        .topbar-brand {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .pulse-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: var(--mint);
            box-shadow: 0 0 10px var(--mint);
            animation: pulseGlow 2.2s ease-in-out infinite;
        }

        @keyframes pulseGlow {
            0%, 100% { transform: scale(0.9); opacity: 0.65; }
            50% { transform: scale(1.2); opacity: 1; }
        }

        .topbar-title {
            font-family: var(--font-serif);
            font-size: 14px;
            font-weight: 600;
            letter-spacing: 2.5px;
        }

        .topbar-actions {
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        .species-switch {
            display: inline-flex;
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 999px;
            padding: 3px;
        }

        .switch-btn {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            border: none;
            background: transparent;
            color: var(--text-secondary);
            font-family: var(--font-sans);
            font-size: 12px;
            font-weight: 500;
            padding: 6px 12px;
            border-radius: 999px;
            cursor: pointer;
            transition: all 0.25s ease;
        }

        .switch-btn.active {
            background: var(--theme-tint);
            color: #ffffff;
            border: 1px solid var(--theme-border);
            box-shadow: 0 0 12px var(--theme-glow);
        }

        .dot-blue, .dot-maroon {
            width: 7px;
            height: 7px;
            border-radius: 50%;
        }

        .dot-blue { background: #4ba0ff; box-shadow: 0 0 8px #4ba0ff; }
        .dot-maroon { background: #e03b54; box-shadow: 0 0 8px #e03b54; }

        .btn-primary, .btn-ghost {
            font-family: var(--font-sans);
            font-size: 12px;
            font-weight: 600;
            padding: 8px 14px;
            border-radius: 999px;
            cursor: pointer;
            transition: all 0.25s ease;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .btn-primary {
            background: var(--theme-accent);
            color: #020409;
            border: 1px solid transparent;
            box-shadow: 0 0 16px var(--theme-glow);
        }

        .btn-primary:hover {
            transform: translateY(-1px);
            filter: brightness(1.1);
        }

        .btn-ghost {
            background: rgba(255, 255, 255, 0.04);
            color: var(--text-primary);
            border: 1px solid rgba(255, 255, 255, 0.14);
        }

        .btn-ghost:hover {
            border-color: var(--theme-border);
            background: var(--theme-tint);
        }

        /* Main Page Wrapper */
        .page {
            position: relative;
            z-index: 2;
            max-width: 1120px;
            margin: 28px auto 90px;
            padding: 0 20px;
        }

        /* Hero Showcase Card */
        .hero-card {
            position: relative;
            border-radius: 22px;
            padding: 20px;
            background: var(--bg-surface);
            border: 1px solid var(--theme-border);
            box-shadow: 0 24px 64px rgba(0, 0, 0, 0.55), 0 0 36px var(--theme-glow);
            backdrop-filter: blur(18px);
            overflow: hidden;
            animation: riseIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) both;
        }

        @keyframes riseIn {
            from { opacity: 0; transform: translateY(18px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .hero-svg {
            width: 100%;
            height: auto;
            display: block;
            border-radius: 14px;
        }

        .badge-row {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 10px;
            margin-top: 18px;
        }

        .badge-row img {
            height: 28px;
            border-radius: 6px;
            transition: transform 0.2s ease;
        }

        .badge-row img:hover {
            transform: translateY(-2px);
        }

        .nav-links {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 18px;
            margin-top: 16px;
            font-size: 13px;
        }

        .nav-links a {
            color: var(--theme-accent-soft);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.2s ease;
        }

        .nav-links a:hover {
            color: #ffffff;
        }

        /* Section Layout */
        section {
            margin-top: 44px;
            animation: riseIn 0.8s cubic-bezier(0.16, 1, 0.3, 1) both;
        }

        .section-head {
            display: flex;
            align-items: baseline;
            justify-content: space-between;
            gap: 16px;
            margin-bottom: 18px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.08);
            padding-bottom: 10px;
        }

        .section-eyebrow {
            font-family: var(--font-mono);
            font-size: 11px;
            letter-spacing: 2.5px;
            text-transform: uppercase;
            color: var(--theme-accent);
        }

        .section-title {
            font-family: var(--font-serif);
            font-size: 24px;
            font-weight: 600;
            letter-spacing: 1.5px;
            margin-top: 4px;
        }

        /* Interactive Control Cards */
        .grid-4 {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 14px;
        }

        .grid-2 {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 16px;
        }

        .glass-card {
            background: var(--bg-surface);
            border: 1px solid rgba(255, 255, 255, 0.09);
            border-radius: 16px;
            padding: 18px;
            backdrop-filter: blur(16px);
            transition: transform 0.28s cubic-bezier(0.16, 1, 0.3, 1), border-color 0.28s ease, box-shadow 0.28s ease;
        }

        .glass-card:hover {
            transform: translateY(-4px);
            border-color: var(--theme-border);
            box-shadow: 0 16px 36px rgba(0, 0, 0, 0.4), 0 0 20px var(--theme-glow);
        }

        .card-kicker {
            font-family: var(--font-mono);
            font-size: 11px;
            color: var(--theme-accent);
            margin-bottom: 6px;
        }

        .card-title {
            font-size: 16px;
            font-weight: 600;
            margin-bottom: 6px;
        }

        .card-body {
            font-size: 13px;
            color: var(--text-secondary);
        }

        .metric-bar {
            height: 6px;
            border-radius: 999px;
            background: rgba(255, 255, 255, 0.08);
            margin-top: 12px;
            overflow: hidden;
        }

        .metric-fill {
            height: 100%;
            border-radius: 999px;
            background: linear-gradient(90deg, var(--theme-accent), var(--theme-accent-soft));
            animation: sweepBar 3.6s ease-in-out infinite;
        }

        @keyframes sweepBar {
            0%, 100% { width: 22%; }
            50% { width: 88%; }
        }

        /* Architecture Showcase */
        .arch-frame {
            background: var(--bg-surface-strong);
            border: 1px solid var(--theme-border);
            border-radius: 18px;
            padding: 16px;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
        }

        .arch-frame img {
            width: 100%;
            height: auto;
            display: block;
            border-radius: 10px;
        }

        .stage-tabs {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 16px;
        }

        .stage-tab {
            font-family: var(--font-mono);
            font-size: 12px;
            padding: 8px 14px;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid rgba(255, 255, 255, 0.1);
            color: var(--text-secondary);
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .stage-tab.active {
            background: var(--theme-tint);
            border-color: var(--theme-accent);
            color: #ffffff;
            box-shadow: 0 0 14px var(--theme-glow);
        }

        .stage-detail {
            margin-top: 12px;
            padding: 16px 18px;
            border-radius: 12px;
            background: rgba(6, 11, 22, 0.85);
            border: 1px solid rgba(255, 255, 255, 0.08);
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        .stage-detail code {
            font-family: var(--font-mono);
            font-size: 12px;
            color: var(--theme-accent-soft);
            background: rgba(255, 255, 255, 0.06);
            padding: 2px 7px;
            border-radius: 6px;
        }

        /* Accordion Module Cards */
        details.module-acc {
            background: var(--bg-surface);
            border: 1px solid rgba(255, 255, 255, 0.09);
            border-radius: 14px;
            margin-bottom: 10px;
            overflow: hidden;
            transition: border-color 0.25s ease;
        }

        details.module-acc[open] {
            border-color: var(--theme-border);
        }

        details.module-acc summary {
            list-style: none;
            padding: 14px 18px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: space-between;
            font-weight: 600;
            font-size: 14px;
        }

        details.module-acc summary::-webkit-details-marker {
            display: none;
        }

        .summary-left {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .file-pill {
            font-family: var(--font-mono);
            font-size: 11.5px;
            padding: 3px 9px;
            border-radius: 999px;
            background: var(--theme-tint);
            border: 1px solid var(--theme-border);
            color: var(--theme-accent-soft);
        }

        .acc-body {
            padding: 0 18px 16px;
            font-size: 13.5px;
            color: var(--text-secondary);
            border-top: 1px solid rgba(255, 255, 255, 0.06);
            padding-top: 12px;
        }

        .acc-body ul {
            padding-left: 18px;
            margin-top: 6px;
        }

        .acc-body li {
            margin-bottom: 4px;
        }

        /* AI Build Timeline */
        .phase-list {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 14px;
        }

        .phase-card {
            position: relative;
            background: var(--bg-surface);
            border: 1px solid rgba(255, 255, 255, 0.09);
            border-radius: 16px;
            padding: 18px;
        }

        .phase-num {
            display: inline-block;
            font-family: var(--font-mono);
            font-size: 11px;
            font-weight: 600;
            color: var(--mint);
            background: rgba(52, 211, 153, 0.12);
            border: 1px solid rgba(52, 211, 153, 0.3);
            padding: 3px 8px;
            border-radius: 999px;
            margin-bottom: 10px;
        }

        /* GitHub Exporter Panel */
        .export-panel {
            background: var(--bg-surface-strong);
            border: 1px solid var(--theme-border);
            border-radius: 18px;
            padding: 20px;
            box-shadow: 0 16px 40px rgba(0, 0, 0, 0.45);
        }

        .export-note {
            font-size: 13px;
            color: var(--text-secondary);
            margin-bottom: 14px;
        }

        pre.snippet-box {
            background: #03060d;
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            padding: 16px;
            overflow-x: auto;
            max-height: 360px;
            font-family: var(--font-mono);
            font-size: 12px;
            line-height: 1.55;
            color: #d1e3ff;
        }

        .toast {
            position: fixed;
            bottom: 24px;
            right: 24px;
            z-index: 60;
            padding: 10px 16px;
            border-radius: 12px;
            background: rgba(14, 34, 28, 0.94);
            border: 1px solid rgba(52, 211, 153, 0.5);
            color: #d1fae5;
            font-size: 13px;
            font-weight: 500;
            box-shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
            opacity: 0;
            transform: translateY(12px);
            pointer-events: none;
            transition: all 0.25s ease;
        }

        .toast.show {
            opacity: 1;
            transform: translateY(0);
        }

        footer {
            margin-top: 56px;
            text-align: center;
            color: var(--text-muted);
            font-size: 12px;
        }

        @media (max-width: 960px) {
            .grid-4, .phase-list {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 640px) {
            .grid-4, .grid-2, .phase-list {
                grid-template-columns: 1fr;
            }
            .topbar {
                border-radius: 18px;
                flex-direction: column;
                align-items: stretch;
            }
        }
    </style>
</head>
<body>
    <canvas id="bg-pollen"></canvas>
    <div class="ambient-aura"></div>

    <!-- Top Floating Controls -->
    <nav class="topbar" aria-label="Showcase Controls">
        <div class="topbar-brand">
            <span class="pulse-dot"></span>
            <span class="topbar-title">LILIUM RARA</span>
        </div>

        <div class="topbar-actions">
            <div class="species-switch" role="tablist" aria-label="Preview Species Theme">
                <button class="switch-btn active" id="btn-blue" type="button" onclick="setTheme('blue')">
                    <span class="dot-blue"></span>Sapphire Lily
                </button>
                <button class="switch-btn" id="btn-maroon" type="button" onclick="setTheme('maroon')">
                    <span class="dot-maroon"></span>Velvet Maroon
                </button>
            </div>
            <a class="btn-ghost" href="#github-export">View GitHub Snippet</a>
            <button class="btn-primary" type="button" onclick="copyGitHubReadme()">Copy GitHub README HTML</button>
        </div>
    </nav>

    <main class="page">
        <!-- Hero Banner -->
        <div class="hero-card">
            <img class="hero-svg" src="assets/bluelily-hero.svg" alt="Bluelily LILIUM RARA animated hero banner" />

            <div class="badge-row">
                <a href="https://bluelily.vercel.app" target="_blank" rel="noopener noreferrer">
                    <img src="https://img.shields.io/badge/Live_Demo-bluelily.vercel.app-58a6ff?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
                </a>
                <img src="https://img.shields.io/badge/Engine-Canvas_2D_Zero--GC-1b4fb8?style=for-the-badge" alt="Canvas 2D Zero-GC" />
                <img src="https://img.shields.io/badge/Vision-MediaPipe_Hands_0.4-34d399?style=for-the-badge" alt="MediaPipe Hands 0.4" />
                <img src="https://img.shields.io/badge/Physics-Closed--Form_Springs-ffc129?style=for-the-badge" alt="Closed-Form Springs" />
                <img src="https://img.shields.io/badge/Build-Zero--Dependency_Static-e03b54?style=for-the-badge" alt="Zero-Dependency Static" />
            </div>

            <div class="nav-links">
                <a href="#controls">Gesture Controls</a>
                <a href="#architecture">Architecture Pipeline</a>
                <a href="#modules">Module Breakdown</a>
                <a href="#ai-workflow">Built with AI</a>
                <a href="#github-export">Paste to GitHub</a>
            </div>
        </div>

        <!-- Gesture Controls & Spring Dynamics -->
        <section id="controls">
            <div class="section-head">
                <div>
                    <div class="section-eyebrow">01 · Gesture &amp; Physics Mapping</div>
                    <h2 class="section-title">How Your Hands Drive the Bouquet</h2>
                </div>
            </div>

            <div class="grid-4">
                <div class="glass-card">
                    <div class="card-kicker">LEFT HAND PINCH</div>
                    <div class="card-title">Tepal Bloom</div>
                    <div class="card-body">Thumb-to-index distance normalized by palm size drives critically damped bloom springs (<code>omega = 7.5</code>, <code>zeta = 1.0</code>).</div>
                    <div class="metric-bar"><div class="metric-fill"></div></div>
                </div>

                <div class="glass-card">
                    <div class="card-kicker">RIGHT HAND PINCH</div>
                    <div class="card-title">Stem Growth</div>
                    <div class="card-body">Scales the 32-segment main stem, 6 lanceolate leaves, 2 companion blossoms, and 2 buds (<code>omega = 4.5</code>, <code>zeta = 1.0</code>).</div>
                    <div class="metric-bar"><div class="metric-fill" style="animation-delay: -1.1s;"></div></div>
                </div>

                <div class="glass-card">
                    <div class="card-kicker">PALM / MOUSE VELOCITY</div>
                    <div class="card-title">Tanh Wind Sway</div>
                    <div class="card-body">Horizontal palm sweep or cursor movement feeds an underdamped pendulum spring (<code>omega = 5.5</code>, <code>zeta = 0.62</code>) capped at <code>1.6</code>.</div>
                    <div class="metric-bar"><div class="metric-fill" style="animation-delay: -2.2s;"></div></div>
                </div>

                <div class="glass-card">
                    <div class="card-kicker">SUSTAINED BLOOM &gt;= 0.84</div>
                    <div class="card-title">160-Petal Rain</div>
                    <div class="card-body">Holding full bloom for <code>0.35s</code> triggers a radial flash and 18 seconds of cascading pre-rendered silk petals.</div>
                    <div class="metric-bar"><div class="metric-fill" style="animation-delay: -0.6s;"></div></div>
                </div>
            </div>
        </section>

        <!-- Animated Architecture Diagram + Interactive Stage Explorer -->
        <section id="architecture">
            <div class="section-head">
                <div>
                    <div class="section-eyebrow">02 · Runtime Architecture</div>
                    <h2 class="section-title">End-to-End Zero-GC Signal &amp; Render Pipeline</h2>
                </div>
            </div>

            <div class="arch-frame">
                <img src="assets/bluelily-architecture.svg" alt="Bluelily Runtime Architecture Diagram" />

                <div class="stage-tabs" role="tablist">
                    <button class="stage-tab active" type="button" onclick="selectStage(0, this)">01 Capture</button>
                    <button class="stage-tab" type="button" onclick="selectStage(1, this)">02 OneEuro &amp; HandSlot</button>
                    <button class="stage-tab" type="button" onclick="selectStage(2, this)">03 Analytic Springs</button>
                    <button class="stage-tab" type="button" onclick="selectStage(3, this)">04 Zero-GC Renderers</button>
                    <button class="stage-tab" type="button" onclick="selectStage(4, this)">05 Celebration &amp; UI</button>
                </div>

                <div class="stage-detail" id="stage-detail">
                    <div>
                        <strong id="stage-name">Webcam Capture &amp; MediaPipe Hands</strong>
                        <p id="stage-desc" style="color: var(--text-secondary); font-size: 13px; margin-top: 4px;">
                            <code>camera_utils@0.3</code> streams <code>1280x720</code> video into <code>@mediapipe/hands@0.4</code> (<code>maxNumHands: 2</code>, <code>minDetectionConfidence: 0.65</code>), with pointer fallback when idle.
                        </p>
                    </div>
                    <div id="stage-files">
                        <code>index.html</code> <code>js/gesture.js</code>
                    </div>
                </div>
            </div>
        </section>

        <!-- Module Deep-Dive -->
        <section id="modules">
            <div class="section-head">
                <div>
                    <div class="section-eyebrow">03 · Codebase Internals</div>
                    <h2 class="section-title">Every Subsystem Explained</h2>
                </div>
            </div>

            <details class="module-acc" open>
                <summary>
                    <span class="summary-left"><span class="file-pill">js/lily.js</span> Procedural Botanical Renderer (1,233 lines)</span>
                    <span>11-Pass Tepal Shader</span>
                </summary>
                <div class="acc-body">
                    Renders the centerpiece six-tepal lily, two companion flowers, two buds, and six lanceolate leaves with zero per-frame object allocations.
                    <ul>
                        <li>Pre-allocated buffers: <code>stemPointsPool</code> (33 points), <code>pedicelPool</code> (4 branches), and typed <code>Float32Array</code> station arrays (<code>scr</code>, length 24).</li>
                        <li>Deterministic anatomy via <code>LilyRng.create</code> (seed <code>0x9E3779B1 ^ (variant * 7919 + 13)</code>) for consistent tepal waves, knots, blemishes, and 20 to 34 papillae freckles.</li>
                        <li>Per-tepal dual springs (<code>sBase</code> critically damped, <code>sTip</code> underdamped) driven by quintic <code>openCurve</code> targets so outer tepals open before inner tepals.</li>
                        <li>Eleven sequential rendering passes per petal: contact shadow, 5-stop gradient, calyx green, subsurface scattering, throat and nectar furrow, midrib, secondary veins and fold, 3-tier freckles, directional lighting, screen sheen, and rim stroke.</li>
                    </ul>
                </div>
            </details>

            <details class="module-acc">
                <summary>
                    <span class="summary-left"><span class="file-pill">js/gesture.js</span> MediaPipe Tracking &amp; Self-Calibration</span>
                    <span>OneEuro + Hold/Decay</span>
                </summary>
                <div class="acc-body">
                    Converts raw 21-landmark hand detections into smooth botanical targets without snapped resets during camera dropouts.
                    <ul>
                        <li>Filters all 21 landmark coordinates through 42 <code>OneEuroFilter</code> instances plus a dedicated <code>pinchFilter</code>.</li>
                        <li>Two-hand geometric sorting assigns physical left/right slots and votes (<code>&gt;= 8</code> frames) to verify MediaPipe's mirrored label orientation.</li>
                        <li>Holds last pinch for <code>0.22s</code> on dropout, then relaxes exponentially (<code>decayTau: 0.9s</code>) toward rest (<code>bloom: 0.15</code>, <code>growth: 0.45</code>).</li>
                    </ul>
                </div>
            </details>

            <details class="module-acc">
                <summary>
                    <span class="summary-left"><span class="file-pill">js/noise.js</span> Signal Math &amp; Closed-Form Springs</span>
                    <span>60 / 120 / 144 Hz Exact</span>
                </summary>
                <div class="acc-body">
                    Provides <code>OrganicNoise</code> (16 seeded 5-harmonic sine channels), <code>MathUtils</code>, analytic <code>Spring</code> solvers (exact closed-form equations for critically damped and underdamped oscillators), and <code>OneEuroFilter</code>.
                </div>
            </details>

            <details class="module-acc">
                <summary>
                    <span class="summary-left"><span class="file-pill">js/particles.js</span> &amp; <span class="file-pill">js/celebration.js</span> Atlas-Backed Effects</span>
                    <span>75+50 Pollen · 160 Petals</span>
                </summary>
                <div class="acc-body">
                    <code>PollenSpriteAtlas</code> pre-renders a <code>5x4</code> grid of <code>48x48</code> glow sprites per species to eliminate per-frame <code>shadowBlur</code> overhead, feeding 75 ambient motes and 50 swap-removed burst grains. <code>LilyPetalAtlas</code> pre-renders 12 silk petal canvases per species for the 160-petal celebration rain.
                </div>
            </details>

            <details class="module-acc">
                <summary>
                    <span class="summary-left"><span class="file-pill">js/app.js</span>, <span class="file-pill">js/species.js</span> &amp; <span class="file-pill">js/ui.js</span></span>
                    <span>DPR Orchestrator &amp; Themes</span>
                </summary>
                <div class="acc-body">
                    <code>InteractiveLilyApp</code> locks backing-store DPI up to <code>maxDpr: 2</code>, watches live display DPI changes with <code>matchMedia</code>, reuses a single <code>renderState</code> payload, and synchronizes <code>UIManager</code> CSS variables for <strong>Sapphire Celestial Lily</strong> and <strong>Velvet Obsidian Lily</strong>.
                </div>
            </details>
        </section>

        <!-- How We Built This Using AI -->
        <section id="ai-workflow">
            <div class="section-head">
                <div>
                    <div class="section-eyebrow">04 · AI-Assisted Engineering Story</div>
                    <h2 class="section-title">How We Built Bluelily Using AI</h2>
                </div>
            </div>

            <div class="phase-list">
                <div class="phase-card">
                    <span class="phase-num">PHASE 1</span>
                    <div class="card-title">Sprite Atlas &amp; Pooling</div>
                    <div class="card-body">Replaced live <code>shadowBlur</code> calls and string allocations with an offscreen <code>5x4</code> <code>PollenSpriteAtlas</code> and fixed ambient/burst object pools.</div>
                </div>
                <div class="phase-card">
                    <span class="phase-num">PHASE 2</span>
                    <div class="card-title">Analytic Motion &amp; Filters</div>
                    <div class="card-body">Upgraded frame-dependent lerps to closed-form <code>Spring</code> math, <code>OneEuroFilter</code> landmark smoothing, and 12 pre-rendered celebration petal textures.</div>
                </div>
                <div class="phase-card">
                    <span class="phase-num">PHASE 3</span>
                    <div class="card-title">Zero-GC Renderer</div>
                    <div class="card-body">Rebuilt <code>LilyRenderer</code> around typed <code>Float32Array</code> station buffers, pooled pedicels/stems, direct context pathing, and cached HSL species palettes.</div>
                </div>
                <div class="phase-card">
                    <span class="phase-num">PHASE 4</span>
                    <div class="card-title">State-Batched Loop</div>
                    <div class="card-body">Eliminated per-frame closure and state allocations in <code>InteractiveLilyApp</code> with DPR-capped resizing and wall-clock <code>dtSec</code> clamping.</div>
                </div>
            </div>

            <div class="glass-card" style="margin-top: 16px;">
                <div class="card-kicker">AGENT SKILLS TOOLCHAIN (skills-lock.json)</div>
                <div class="card-body">
                    Thirty-five installed skills in <code>.agents/skills/</code> supported specialized development passes: <code>taste-skill</code>, <code>design-engineering</code>, and <code>frontend-design</code> for the obsidian glassmorphic UI; <code>three-brain</code>, <code>codex-review</code>, and <code>grill-me-codex</code> for cross-model design review; <code>clarity</code> for documentation; and <code>playwright</code> / <code>browser-harness</code> for browser verification.
                </div>
            </div>
        </section>

        <!-- GitHub-Safe README HTML Exporter -->
        <section id="github-export">
            <div class="section-head">
                <div>
                    <div class="section-eyebrow">05 · Paste Directly Into GitHub</div>
                    <h2 class="section-title">GitHub-Compatible Animated README Snippet</h2>
                </div>
                <button class="btn-primary" type="button" onclick="copyGitHubReadme()">Copy Snippet</button>
            </div>

            <div class="export-panel">
                <p class="export-note">
                    GitHub strips inline <code>&lt;style&gt;</code>, <code>&lt;script&gt;</code>, and <code>&lt;canvas&gt;</code> tags inside repository <code>README.md</code> files. To keep full animations, gradients, and the animated architecture diagram live on GitHub, paste the snippet below into <code>README.md</code> and keep <code>assets/bluelily-hero.svg</code> and <code>assets/bluelily-architecture.svg</code> in your repository.
                </p>
                <pre class="snippet-box" id="github-snippet"></pre>
            </div>
        </section>

        <footer>
            Bluelily (LILIUM RARA) · Designed by Abie Aaron · Zero-Dependency Botanical Canvas Engine
        </footer>
    </main>

    <div class="toast" id="toast">Copied GitHub-safe README HTML to clipboard.</div>

    <script>
        // 1. Species Theme Switcher (mirrors UIManager tokens)
        function setTheme(species) {
            const isMaroon = species === 'maroon';
            document.body.classList.toggle('theme-maroon', isMaroon);
            document.getElementById('btn-blue').classList.toggle('active', !isMaroon);
            document.getElementById('btn-maroon').classList.toggle('active', isMaroon);
            particleHue = isMaroon ? 38 : 45;
            accentRgb = isMaroon ? '224, 59, 84' : '88, 166, 255';
        }

        // 2. Interactive Architecture Stage Explorer
        const STAGES = [
            {
                name: '01 · Webcam Capture & MediaPipe Hands',
                desc: '<code>camera_utils@0.3</code> streams <code>1280x720</code> video into <code>@mediapipe/hands@0.4</code> (<code>maxNumHands: 2</code>, <code>minDetectionConfidence: 0.65</code>), with pointer velocity fallback when idle.',
                files: '<code>index.html</code> <code>js/gesture.js</code>'
            },
            {
                name: '02 · OneEuroFilter & Self-Calibrating HandSlot',
                desc: 'Filters 21 landmarks per hand via 42 <code>OneEuroFilter</code> instances, sorts two-hand geometry to verify mirrored labels, and holds dropouts for <code>0.22s</code> before exponential decay.',
                files: '<code>js/gesture.js</code> <code>js/noise.js</code>'
            },
            {
                name: '03 · Analytic Closed-Form Springs',
                desc: '<code>InteractiveLilyApp</code> advances exact closed-form <code>Spring</code> solvers for <code>bloom</code> (<code>w=7.5, z=1.0</code>), <code>growth</code> (<code>w=4.5, z=1.0</code>), and underdamped <code>wind</code> (<code>w=5.5, z=0.62</code>).',
                files: '<code>js/app.js</code> <code>js/noise.js</code>'
            },
            {
                name: '04 · Zero-GC Procedural Renderers & Sprite Atlases',
                desc: '<code>LilyRenderer</code> traces 32-segment stems, 4 pedicels, and 6-tepal 11-pass flowers using typed <code>Float32Array</code> buffers, paired with a <code>5x4</code> <code>PollenSpriteAtlas</code>.',
                files: '<code>js/lily.js</code> <code>js/particles.js</code> <code>js/species.js</code>'
            },
            {
                name: '05 · Full-Bloom Celebration & Glassmorphic HUD',
                desc: 'Sustaining <code>bloom &gt;= 0.84</code> for <code>0.35s</code> triggers 160 falling silk petals from 12 pre-rendered textures while <code>UIManager</code> syncs root CSS tokens.',
                files: '<code>js/celebration.js</code> <code>js/ui.js</code> <code>style.css</code>'
            }
        ];

        function selectStage(idx, btn) {
            const s = STAGES[idx];
            document.getElementById('stage-name').textContent = s.name;
            document.getElementById('stage-desc').innerHTML = s.desc;
            document.getElementById('stage-files').innerHTML = s.files;
            document.querySelectorAll('.stage-tab').forEach(el => el.classList.remove('active'));
            btn.classList.add('active');
        }

        // 3. GitHub-Safe README Snippet Generator
        const GITHUB_SNIPPET = `<div align="center">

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
| **Left hand** | Thumb-to-index pinch | Opens and closes six tepals | \`bloom\` (\`0.0\` to \`1.0\`) |
| **Right hand** | Thumb-to-index pinch | Scales stem and pedicels | \`growth\` (\`0.1\` to \`1.0\`) |
| **Either hand** | Horizontal palm sweep | Bends bouquet and pollen | \`windForce\` (max \`1.6\`) |
| **Mouse** | Horizontal cursor sweep | Fallback wind force | \`pointer.vel\` |
| **Left hold** | Sustain \`bloom >= 0.84\` (\`0.35s\`) | 160-petal rain sequence | \`CelebrationManager\` |

</div>

## Architecture

<div align="center">
  <img src="assets/bluelily-architecture.svg" alt="Bluelily Runtime Pipeline and Zero-GC Architecture" width="100%" />
</div>

<details>
<summary>Inspect Zero-GC Render &amp; Physics Subsystems</summary>

- **\`js/noise.js\`**: Closed-form analytic \`Spring\`, speed-adaptive \`OneEuroFilter\`, and 5-octave \`OrganicNoise\`.
- **\`js/gesture.js\`**: MediaPipe Hands \`@0.4\`, 42 landmark filters per hand, two-hand label calibration, and \`0.22s\` dropout hold.
- **\`js/lily.js\`**: 32-segment stem, 4 pedicels, 6 lanceolate leaves, and 11-pass tepal shading using pre-allocated \`Float32Array\` buffers.
- **\`js/particles.js\`**: Pre-rendered \`5x4\` \`PollenSpriteAtlas\` with 75 ambient and 50 burst pooled motes.
- **\`js/celebration.js\`**: 12 pre-rendered petal textures driving 160 falling petals across \`expand\`, \`storm\`, \`reveal\`, and \`fade\`.

</details>`;

        document.getElementById('github-snippet').textContent = GITHUB_SNIPPET;

        async function copyGitHubReadme() {
            const toast = document.getElementById('toast');
            try {
                await navigator.clipboard.writeText(GITHUB_SNIPPET);
                toast.textContent = 'Copied GitHub-safe README HTML to clipboard.';
            } catch (e) {
                toast.textContent = 'Clipboard unavailable. Select and copy from the box below.';
            }
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 2600);
        }

        // 4. Subtle Ambient Pollen Canvas Backdrop
        const canvas = document.getElementById('bg-pollen');
        const ctx = canvas.getContext('2d');
        let particleHue = 45;
        let accentRgb = '88, 166, 255';
        let w = 0, h = 0;

        function resizeBg() {
            const dpr = Math.min(window.devicePixelRatio || 1, 2);
            w = window.innerWidth;
            h = window.innerHeight;
            canvas.width = Math.round(w * dpr);
            canvas.height = Math.round(h * dpr);
            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        }
        window.addEventListener('resize', resizeBg);
        resizeBg();

        const motes = Array.from({ length: 42 }, () => ({
            x: Math.random() * w,
            y: Math.random() * h,
            vx: (Math.random() - 0.5) * 0.25,
            vy: -(Math.random() * 0.35 + 0.12),
            r: Math.random() * 2 + 0.8,
            phase: Math.random() * Math.PI * 2,
            isAccent: Math.random() > 0.65
        }));

        function tickBg(t) {
            ctx.clearRect(0, 0, w, h);
            for (const m of motes) {
                m.x += m.vx + Math.sin(t * 0.001 + m.phase) * 0.18;
                m.y += m.vy;
                if (m.y < -12) {
                    m.y = h + 12;
                    m.x = Math.random() * w;
                }
                if (m.x < -12) m.x = w + 12;
                if (m.x > w + 12) m.x = -12;

                const pulse = 0.35 + 0.55 * Math.sin(t * 0.002 + m.phase);
                ctx.fillStyle = m.isAccent
                    ? `rgba(${accentRgb}, ${pulse * 0.55})`
                    : `hsla(${particleHue}, 95%, 68%, ${pulse * 0.6})`;
                ctx.beginPath();
                ctx.arc(m.x, m.y, m.r, 0, Math.PI * 2);
                ctx.fill();
            }
            requestAnimationFrame(tickBg);
        }
        requestAnimationFrame(tickBg);
    </script>
</body>
</html>

# Lily Point-Lines

An interactive, dependency-free **WebGL 1.0** procedural 3D point-cloud and line-art botanical experience.

## Features
- **Cinematic Growth Story:** Starts from a clean dark canvas, drops a single luminous seed, sprouts upward with branching roots, blooms the first lily (including a close-up side view) before it gracefully wilts, then unfolds the remaining lilies and bud one by one, finishing with a full bouquet and floating pollen motes.
- **Ultra-Realistic Procedural Shading:** Soft circular micro-grains (`gl_PointCoord`), multi-light + subsurface scattering, longitudinal petal veins, and multi-pass FBO Bloom post-processing.
- **Touch & Pointer Controls:**
  - **1-finger / Mouse drag:** 360° orbit with inertia + interactive petal ripple physics
  - **2-finger pinch / Scroll:** Smooth zoom
  - **2-finger drag / Shift+drag:** Pan
  - **Double-tap / `R`:** Reset view · **`Space`:** Pause/Resume
- **4 Botanical Themes:** Crimson, Pure White, Golden Amber, and Bioluminescent.
- **Interactive Chimes:** Optional Web Audio API harp/kalimba chimes triggered on touch/drag (zero background noise).
- **Mobile-Ready & Fast:** Adaptive point density on mobile, cached post-processing uniforms, and automatic FPS guard.
- **PNG Export:** Save high-resolution snapshots directly via **Save**.

## Deploy
Zero build step required — pure static HTML/JS/WebGL:
- **Vercel:** Import this GitHub repository and deploy directly (Framework Preset: `Other`).
- **GitHub Pages:** Enable Pages from the `main` branch (`/ (root)`).

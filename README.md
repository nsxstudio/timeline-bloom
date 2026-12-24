# Timeline Bloom — Emerald Crystal Lotus

A real-time **WebGL2 / GLSL** procedural generative art loop running natively in the browser with zero external 3D libraries or texture assets.

**[Live Browser Demo](https://nsxstudio.github.io/timeline-bloom/)**

![Emerald Crystal Lotus Preview](preview.jpeg)

---

## Visual Breakdown (15.0s Seamless Loop • 60 BPM)

1. **Impact & Unfurl (`0.0s – 3.4s`)** — A faceted emerald-and-gold crystal prism strikes a dark reflective sanctuary floor, cracking the surface with Voronoi light veins and unfurling **18 translucent petals** across three concentric tiers around **12 glowing core stamens**.
2. **Ripple & Awakening (`3.5s – 7.9s`)** — Three harmonic heartbeats send emerald-gold shockwaves outward, blooming **88 instanced lotus blossoms** across the horizon, igniting dual spiral energy wisps, emerald aurora curtains, and a glowing **Torii gate** beneath an eclipsed corona.
3. **Dissolve & Vortex Reclaim (`9.0s – 15.0s`)** — The lotus field dissolves into **7,000 luminous motes** that spiral inward along a quintic vortex curve, fusing back into the suspended crystal prism for a seamless loop.

---

## Technical Highlights

* **Zero Dependencies:** Single self-contained `index.html` using raw **WebGL2 (`GLSL ES 3.00`)** and vanilla JavaScript.
* **Custom Shader Pipeline:**
  * Ray-marched convex crystal prism with internal refraction and Fresnel reflections (`PRISM_FS`).
  * Procedural environment pass featuring multi-octave ridge mountains, Voronoi surface cracks, a hexagonal rune halo, Torii gate SDF, and emerald aurora curtains (`SANCTUARY_FS`).
  * Instanced 3D petal mesh with per-tier hinge kinematics, subsurface core glow, and vein shockwaves (`LOTUS_VS` / `LOTUS_FS`).
  * Two-pass separable Gaussian bloom and filmic tone mapping (`BLOOM_BLUR_FS` / `COMPOSITE_FS`).

---

## Run Locally

No build step required—open `index.html` directly in any modern desktop or mobile browser with WebGL2 enabled.

---

## License

MIT License — built by **NSX Studio**.

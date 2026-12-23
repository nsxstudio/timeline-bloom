# timeline-bloom

A 16.37-second seamless procedural animation built with WebGL2 and custom GLSL shaders, designed to run natively at 60fps in mobile and desktop browsers without external libraries or pre-rendered textures.

**Live Preview:** https://nsxstudio.github.io/timeline-bloom/

## Scene Timeline

1. **Impact (`0.0s – 1.6s`)** — A faceted emerald-and-gold crystal descends onto a frozen lake, fracturing the surface into Voronoi ice cracks and scattering frost particles.
2. **Bloom (`1.6s – 4.0s`)** — The crystal opens into a multi-layered translucent lotus surrounded by a pulsing geometric rune halo and dual spiraling energy wisps.
3. **Awakening (`4.0s – 9.8s`)** — Three harmonic shockwaves ripple across the ice, blooming a field of secondary lotuses, igniting emerald-and-gold northern lights with a celestial eclipse arc, and lighting the runes along a distant Torii gate.
4. **Return (`9.8s – 16.37s`)** — The petals dissolve into rising bioluminescent grains that swirl back together to reform the crystal for a seamless loop.

## Technical Notes

- **Zero Dependencies:** Single self-contained `index.html` using raw WebGL2 (`#version 300 es`) and vanilla JavaScript.
- **Mobile GPU Pipeline:** Uses `RGBA8` offscreen render targets and a two-pass separable bloom filter (`BLUR_FS`) to prevent half-float precision overflow on mobile GPUs while maintaining 60fps playback.
- **Procedural Geometry & World:** Ridged-noise raymarched mountains, instanced petal meshes, Voronoi hairline ice fractures, and custom GLSL aurora curtains.

## Running Locally

Open `index.html` in any WebGL2-enabled browser (Chrome, Safari, Firefox, or mobile WebView). No build step or local server required.

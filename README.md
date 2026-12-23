# timeline-bloom

A faceted emerald crystal drops onto a frozen lake, opens into a lotus, and its shockwaves wake the shoreline around it. A seamless 16.37-second loop built in WebGL2 and GLSL, with no 3D engine and no image files.

**Live demo:** https://nsxstudio.github.io/timeline-bloom/

![timeline-bloom](preview.jpg)

The first shockwave blooms a field of 85 lotuses across the water, the second brings out the northern lights and eclipse ring behind the mountains, and the third ignites the runes along the Torii gate. Then every flower dissolves into grains of light that spiral back together and reform the crystal again.

## Run

Open `index.html` in any modern desktop or mobile browser with WebGL2 enabled, or open the live link above. No build tools or local server needed.

The post-processing pipeline uses clamped `RGBA8` render targets with a two-pass separable bloom so it runs smoothly at 60fps on mobile GPUs without half-float precision glitches.

## How it works

The lotus is a procedural mesh of 17 petals across three rings and 11 central needles, drawn with translucent ice shading, frost edges, and a pulsing hex-rune halo on the water. Around 6,800 particles sit on the mesh surfaces and energy wisps, each storing both its petal position and its target point inside the crystal so the bloom can dissolve and reform cleanly.

The crystal is ray-traced as an intersection of 30 planes. Rays refract on entry, bounce twice inside through a glowing golden core, and split slightly by wavelength for colored edges.

The mountains are ray-marched from a ridged-noise height map, the lake fractures along a Voronoi grid, and events are timed to 18 beats at 66 BPM so everything returns to its exact starting state at 16.37 seconds.

## License

MIT

# Creature machine

Real-time procedural creatures in the browser. Each specimen is grown from a seed: a soft body covered in thousands of beads, trumpets, pins, tentacles, fronds and ribbons, lit like studio macro photography. You can orbit it, touch it, send pulses through it, mutate it, and change its anatomy with live sliders.

**[Open the live demo](https://boona13.github.io/creature-machine/)**

![A porcelain polyp specimen: cream bead domes ringed by pleated rows of lavender bells](media/poster.jpg)

## Controls

| Input | What it does |
|---|---|
| Drag | Orbit the specimen |
| Scroll | Zoom, down to macro range |
| Move over the creature | Organs bend away from the pointer (Push, Pull, Retract or Bloom under Touch) |
| Click the creature | Send a pulse across its surface |
| Space | Grow a new specimen from one of 20 species |
| M | Mutate: same species, new seed |
| C | Recolour |
| H | Hide the interface |

The Anatomy panel has sliders for every tissue (length, thickness, curl, droop, flare, pleats, ruffles, colours, translucency) and for the lens and lights (aperture, focus, key light, bounced light, wax softness, bloom, grain).

## Run it locally

There is no build step. Serve the folder and open it:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. three.js and the two fonts load from public CDNs, so you need a network connection.

## Browser support

The main page uses three.js r187's WebGPU renderer. It was developed and tested in Chrome on macOS with an Apple GPU. three.js falls back to WebGL 2 on its own where WebGPU is missing, but that path is untested here. `classic.html` is an earlier WebGL build (three.js r170, 10 species, no global illumination) kept as a fallback.

## How it works

Everything is in `index.html`.

- **Body.** A handful of capsules, spheres and ellipsoids are blended into a smooth signed-distance field (knots, twisted ropes, lobes, corals, stars, domes) and meshed with surface nets on a 72³ grid.
- **Placement.** Points are sampled on the body and packed with Poisson-disc spacing. Voronoi cells laid over the surface decide where each tissue grows, which is what puts trumpets along seams and beads inside them.
- **Organs.** One node-material graph grows every organ from a unit tube on the GPU. Each instance has a root, a normal and a curl direction, and its spine is bent by curl, gravity, sway and touch. Four profiles cover the instanced organs: tapered tentacle, pin with a bulb, hollow trumpet and bead.
- **Branches and frills.** Shapes that have to merge are built as real surfaces. Each coral frond is a small tree of limbs blended as a signed-distance field and meshed, so forks flow into each other. Each frill is one continuous sheet that follows the body's spine, rooted on the surface, ruffled and animated on the GPU.
- **Surface.** Pores, mottling, pleats and ruffled lips are procedural. The look is wax, not plastic: three.js's subsurface material is driven by how thin each organ is, and a diffusion pass spreads light sideways along surfaces so small-scale shading stays soft.
- **Light.** A softbox studio environment, a soft-shadowed key light, and screen-space global illumination so neighbouring organs light and tint each other.
- **Lens.** Temporal anti-aliasing and upscaling, a depth-of-field pass that sizes its kernel to the blur reaching each pixel, bloom, and a film grade.

## Credits

- Inspired by [Florian Baumann's creature film](https://x.com/_florianbaumann/status/2128806626711027799). This project is an independent procedural take on that look and uses none of the film's assets.
- Built with [three.js](https://threejs.org).
- Written with Claude in Claude Code.

## Licence

MIT. See [LICENSE](LICENSE).

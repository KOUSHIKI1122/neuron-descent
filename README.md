<p align="center">
  <img src="assets/banner.svg" alt="Neuron Descent: a point-cloud brain with a firing wave, ground rings and a pulsing neuron network" width="100%">
</p>

<p align="center">
  <img alt="no dependencies" src="https://img.shields.io/badge/dependencies-0-ffb347?style=flat-square&labelColor=0d5260">
  <img alt="canvas 2d" src="https://img.shields.io/badge/engine-custom_3D_on_canvas-7ef0d4?style=flat-square&labelColor=0d5260">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-ff9fcf?style=flat-square&labelColor=0d5260">
</p>

# Neuron Descent

[**Try it live →**](https://koushiki1122.github.io/neuron-descent/)

A scroll-driven 3D dive from the whole brain down to a single synapse. Scroll and the camera flies through a point-cloud brain, falls between a network of neurons, rides along an axon, and ends at the gap where one cell talks to the next.

The 3D is a tiny hand-written engine on a 2D canvas: perspective projection, depth fog, additive glow and soft ground shadows. There is no Three.js and no build step, so the whole project is one HTML file.

## The journey

| Scroll | What you see | Scale shown |
| --- | --- | --- |
| Start | A rotating point-cloud brain over a soft shadow, with a wave of firing sweeping across it | about 10 cm |
| Early | The camera dives through the brain into a corridor of neurons with pulses running along the connections | about 1 mm |
| Middle | An axon glows beside you while action potentials race down it | about 100 µm |
| End | A presynaptic terminal full of vesicles releases neurotransmitters across the cleft onto receptors | about 20 nm |

## Why it works

- **Depth from several cues at once.** Perspective, fog, parallax from drifting dust, a ground shadow and pointer-driven yaw all say "3D" together.
- **A scale bar that changes.** The label at the bottom right tells you how far you have zoomed, so the descent feels like a real journey rather than a camera trick.
- **One motion at a time.** Ambient movement is limited to the slow brain turn and the pulses. Everything else answers your scroll or pointer.

## Run it

```bash
git clone https://github.com/KOUSHIKI1122/neuron-descent.git
cd neuron-descent
python -m http.server 8000   # or just open index.html
```

Open `http://localhost:8000` and scroll.

## Project layout

```
neuron-descent/
├── index.html          # world, camera, renderer and UI in one file
└── assets/
    └── banner.svg      # animated banner (SMIL, renders on GitHub)
```

## Make it yours

- **Camera path:** edit the `KF` keyframes, each a pair of scroll progress and camera depth.
- **Palette:** the sprite colours and CSS variables at the top of the file.
- **Brain density:** change `BN`; the brain surface is generated from two lumpy ellipsoids.
- **Synapse timing:** the burst cycle is 4 seconds, with three staggered pulses.
- `prefers-reduced-motion` slows all ambient motion to a crawl.

## Ideas to add next

- Swap the point cloud for a real brain mesh and compare it to this one
- Webcam head tracking for parallax
- Sound: a soft tick for each neurotransmitter burst
- A quiz section after the synapse

## Facts used

Roughly 86 billion neurons in the human brain; fast myelinated axons conduct at up to about 100 m/s; the synaptic cleft is tens of nanometres wide.

## License

MIT

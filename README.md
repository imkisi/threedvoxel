# 3D Botanical Voxel Tree

An interactive 3D tree visualization built with Three.js. Navigate a procedural botanical voxel tree where folders bloom into branching canopy clusters and files open in a frosted-glass preview card.

[![Live Preview](https://img.shields.io/badge/Live_Preview-Coming_Soon-669928?style=flat-square&logo=vercel&logoColor=white)](#live-preview)
[![Three.js](https://img.shields.io/badge/Three.js-0.160.0-1d2916?style=flat-square&logo=three.js&logoColor=white)](https://threejs.org/)
[![No Build Step](https://img.shields.io/badge/Build-Zero_Config-82b830?style=flat-square)](#quick-start)

---

## Live Preview

- **Demo:** [https://imkisi.github.io/threedvoxel/](https://imkisi.github.io/threedvoxel/)

---

## Features

- **Procedural Voxel Tree** — Floating mossy base island, sculpted trunk with flaring roots, and organic Catmull-Rom voxel branches rendered via `THREE.InstancedMesh`.
- **Interactive Branching** — Click folder nodes to bloom or collapse subtrees with smooth animated voxel growth and camera focus transitions.
- **3D-to-2D Projected Labels** — Depth-sorted frosted pill overlays that stay crisp and clickable during full 360° orbiting.
- **Ambient Atmosphere** — Soft hemisphere/directional shadow lighting, subtle canopy wind sway, and drifting pollen particles.
- **Zero Build Pipeline** — Single-file entry point (`index.html`) using Tailwind CSS CDN and ES module import maps.

---

## Controls

| Action | Control |
| :--- | :--- |
| Orbit camera | Drag |
| Zoom in / out | Scroll |
| Expand / collapse folder | Click folder pill |
| Inspect file | Click file pill |
| Expand entire tree | **Expand All** button |
| Reset camera | **Reset View** button |
| Close preview card | `Esc` or click backdrop |

---

## Tech Stack

- **3D Engine:** Three.js `0.160.0` (`OrbitControls`, `InstancedMesh`, `CatmullRomCurve3`, `PCFSoftShadowMap`)
- **Styling:** Tailwind CSS CDN, glassmorphic CSS overlays, Inter & JetBrains Mono fonts
- **Runtime:** Native ES Modules via browser `<script type="importmap">`

---

## License

MIT

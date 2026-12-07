# Widebody Kit 3D Configurator

The public front page of **[widebody-kit.com](https://widebody-kit.com)**: a browser-based three.js / WebGL configurator by **[Hoss Design USA](https://hossdesignusa.com)** for viewing vehicles in 3D and previewing paint, wheels, and wide body styling.

**Live demo:** https://widebody-kit.com

## What it does

- Opens with a default car in the Hoss Design USA lighting-garage environment, behind the "WIDEBODY·KIT / INITIALIZING ENGINE" pre-loader.
- **Add Model**: load your own `.glb` / `.gltf` model.
- **Paint**: body color, finish presets, and fine-tuning (metalness, roughness, clearcoat).
- **Wheels**: alloy wheel color and finishes, with restore to factory original.
- Screenshot, fullscreen, auto-rotate, and reset view.
- iPhone and iPad safeguards (device-pixel-ratio cap, lighter WebGL settings, crash-recovery screen).

## Tech stack

- [three.js](https://threejs.org/) r182 (WebGL rendering, GLTF / Draco / KTX2 loaders)
- [React](https://react.dev/) 18.3.1 (UI)
- [Dexie](https://dexie.org/) (IndexedDB)
- [Draco](https://google.github.io/draco/) and [Basis Universal](https://github.com/BinomialLLC/basis_universal) decoders for compressed models and textures
- Built with [Vite](https://vitejs.dev/)

## About this repository

This is the production build of the public front page, so the JavaScript is minified build output. The server-side model library and the private body kit design tools are not included.

## Run locally

No build step. Serve the folder over HTTP (not `file://`):

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080/. The 3D viewer, paint, wheels, and model upload all work; the saved-model Library is empty without the server.

## Layout

```
index.html                          Page shell, pre-loader, iOS safeguards
assets/                             App bundle, React and three.js vendor bundles, styles
draco/, basis/                      Draco and Basis/KTX2 decoders
environments/hdu-lighting-garage/   Garage environment (glTF + textures)
urus_master_v1_final_new.glb        Default car model
```

## Third-party components

- three.js: MIT. React: MIT. Dexie: Apache-2.0.
- Draco and Basis Universal decoders: Apache-2.0 (see `draco/README.md`, `basis/README.md`).
- Inter font: SIL Open Font License 1.1.

## License

© Hoss Design USA. All rights reserved. See [LICENSE](LICENSE).

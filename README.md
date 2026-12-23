# Harena — Offline Edition

[**Play Harena**](https://leomarston.github.io/harena/) · [Download the full editable client source and assets](https://github.com/leomarston/harena/blob/main/Harena-offline-source.zip) · [Original game](https://harena.playharena.workers.dev/)

![Original Harena gameplay preview, credited to the creator](https://leomarston.github.io/harena/preview.jpg)

Four elemental fighters: **Water (Maris), Earth (Toran), Fire (Cassian), Air (Zefira)**. This copy preserves fighting the computer, same-device two-player mode, practice, original combat rules, characters, animation, arena and graphics settings. Online rooms and matchmaking are intentionally disabled. The original multiplayer server was not recovered.

## Source and local play

The ZIP contains 19 readable JavaScript modules, HTML/CSS, models, animations, all quality-tier textures, Three.js and local fonts. Download and extract it, run `python3 -m http.server 8000`, then open http://localhost:8000/ with a WebGL 2-capable browser. No original-host connection or multiplayer server is needed.

All 19 JS syntax checks passed, and deterministic CPU match simulations for all four elements, practice and local dual movement passed. GitHub Pages deployment was verified; rendered gameplay in the cloud browser was blocked by unavailable WebGL 2. The picture above is the creator's authentic preview, not a new playtest screenshot.

## Credits

The original creator retains ownership of Harena. Permission to publish was reported by the repository owner; the game code is not relicensed here. The original in-game credits are retained. This is the publicly served browser client, not the original development/server repo.

- Quaternius character bodies, modular fantasy clothes and animation libraries (CC0).
- Poly Haven textures and models (CC0).
- The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217; BVH conversion by Bruce Hahne. No standalone motion-data resale.
- Three.js r170 (MIT), Forum and Alegreya Sans (SIL OFL) — licenses included in the archive.
- Harena gameplay preview by the original creator.

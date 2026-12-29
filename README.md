# Dinosaur Game — Mint Models

A dinosaur runner using real 3D GLB dinosaur models instead of procedural geometry.
Pick from 9 species, then run, jump, and duck past rocks, logs, thorn bushes, and low branches.

**Live:** https://sabertoothlyon.github.io/dinosaur-game-mint/

## Species

Velociraptor, Triceratops, Stegosaurus, Spinosaurus, Parasaurolophus,
Brachiosaurus, Ankylosaurus, Allosaurus, Tyrannosaurus.

Models lazy-load per selected species (only the dinosaur you pick downloads),
with a procedural placeholder shown while it streams in. Most free Mint models
are static single meshes (no skeleton), so idle/run motion is whole-body: bob,
breathing, sway, and a gentle turn while picking. Two species are rigged and
played via AnimationMixer, crossfaded between picking and running with the run
clip's speed scaled to game speed: the Velociraptor (static Mint mesh auto-rigged
in pure Python — 24 bones, procedural Idle/Walk/Run clips) and the Tyrannosaurus
(rigged low-poly model, 51 bones, converted from .blend to GLB with authored
Walk and Idle clips). Embedded textures were
downscaled from 2048² to 1024² to roughly halve each file (~0.85–1.3 MB each).

## Credits

- Dinosaur models: [mint.gg](https://mint.gg/free-3d-dinosaur-models) free 3D model
  library, dedicated to the public domain under
  [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) —
  no attribution required, credited here anyway.
- Tyrannosaurus model: "low-poly t-rex" (Blend #87231) from
  [Blend Swap](https://www.blendswap.com/blends/view/87231), released under
  [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) and marked Fan
  Art / non-commercial. Converted from .blend (Blender 2.78) to GLB, materials
  recolored, Walk/Idle clips authored for this game.
- Rendering: [Three.js](https://threejs.org/) (vendored in `lib/`).

## Controls

- Space / ↑ / W or tap: jump (also starts the run)
- ↓ / S: duck (slams you down mid-air)
- ← / →: switch dinosaur
- Touch buttons on coarse pointers

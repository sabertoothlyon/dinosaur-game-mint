# Dinosaur Game — Mint Models

A dinosaur runner using real 3D GLB dinosaur models instead of procedural geometry.
Pick from 8 species, then run, jump, and duck past rocks, logs, thorn bushes, and low branches.

**Live:** https://sabertoothlyon.github.io/dinosaur-game-mint/

## Species

Velociraptor, Triceratops, Stegosaurus, Spinosaurus, Parasaurolophus,
Brachiosaurus, Ankylosaurus, Allosaurus.

Models lazy-load per selected species (only the dinosaur you pick downloads),
with a procedural placeholder shown while it streams in. The free Mint models are
static single meshes (no skeleton), so idle/run motion is whole-body: bob,
breathing, sway, and a gentle turn while picking. Embedded textures were
downscaled from 2048² to 1024² to roughly halve each file (~0.85–1.3 MB each).

## Credits

- Dinosaur models: [mint.gg](https://mint.gg/free-3d-dinosaur-models) free 3D model
  library, dedicated to the public domain under
  [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) —
  no attribution required, credited here anyway.
- Rendering: [Three.js](https://threejs.org/) (vendored in `lib/`).

## Controls

- Space / ↑ / W or tap: jump (also starts the run)
- ↓ / S: duck (slams you down mid-air)
- ← / →: switch dinosaur
- Touch buttons on coarse pointers

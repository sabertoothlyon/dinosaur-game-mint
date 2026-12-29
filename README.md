# Dinosaur Game — Mint Models

A dinosaur runner using real 3D GLB dinosaur models instead of procedural geometry.
Pick from 9 species, then run, jump, and duck past rocks, logs, thorn bushes, and low branches.

**Live:** https://sabertoothlyon.github.io/dinosaur-game-mint/

## Species

Velociraptor, Triceratops, Stegosaurus, Spinosaurus, Parasaurolophus,
Brachiosaurus, Ankylosaurus, Allosaurus, Tyrannosaurus.

Models lazy-load per selected species (only the dinosaur you pick downloads),
with a procedural placeholder shown while it streams in. **All 9 species are
rigged and animated** via AnimationMixer, crossfaded between picking and
running with clip speed scaled to game speed. The eight Mint meshes (static
single meshes as downloaded) were auto-rigged in pure Python — 21–25 bones
each including a jaw bone, region-masked weights, procedural Idle/Walk/Run
clips (diagonal-pair gait for the quadrupeds) plus a **Roar** clip: jaw opens,
head throws back. The Tyrannosaurus is a rigged low-poly model converted from
.blend to GLB with authored Walk/Idle and an appended Roar clip. Tap the
dinosaur (or the Roar button) to roar — synthesized roar sound included,
toggleable; dinosaurs also roar on run start and wipeout.

**Showcase:** [showcase.html](https://sabertoothlyon.github.io/dinosaur-game-mint/showcase.html)
— orbit any of the 9 species and play Idle/Walk/Run/Roar.

Embedded textures were downscaled from 2048² to 1024² (~1.3–1.8 MB per rigged GLB).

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

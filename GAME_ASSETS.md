# Ashwood County — 3D Asset Research & Integration Notes

This file records the art sources researched for the open-world survival game and the intended integration path. The game is inspired by round-based horde survival systems, but its setting, enemies, weapons, map, names, and mechanics are original.

## What is in the game right now

- The county environment, vehicles, stations, pickups, zombie silhouettes, and first-person weapon meshes are generated procedurally in Three.js.
- The weapon meshes are custom multi-part geometry (receiver, barrel, sights, magazine, stock/handguard, muzzle flash, and hand/forearm shapes), not ripped Call of Duty assets.
- Zombie enemies are original procedural characters with walker, runner, and brute variants. The current models are a fallback art style; downloaded third-party model archives have **not** been copied into this repository.

## Recommended legal model sources

### 1. Quaternius — Zombie Apocalypse Kit

- Pack page: https://quaternius.com/packs/zombieapocalypsekit.html
- Public download folder: https://drive.google.com/drive/folders/1mWP6sCHun7OUMHQeDNZLrXTteXlzWg_t?usp=sharing
- The pack page describes 60 models, including four playable characters with animation sets, four enemy types, two dogs, and environment/vehicle models. It offers glTF as well as FBX, OBJ, and Blender formats.
- The pack page identifies the license as CC0.

**Recommended use:** use the glTF versions of the undead, survivor characters, vehicles, and environment props. Keep the procedural zombie as a fallback for missing files.

### 2. Quaternius — Ultimate Guns Pack

- Pack page: https://quaternius.com/packs/ultimategun.html
- Public download folder: https://drive.google.com/drive/folders/12V-mHNB6bnW2WzgpJfRBQd-TG4pOO3yx?usp=sharing
- The pack contains 40 gun models in FBX, OBJ, and Blender formats, and the pack page identifies it as CC0.

**Recommended use:** pick distinct silhouettes for the service pistol, carbine, shotgun, and arc weapon. The supplied files are not listed as glTF on the pack page, so convert selected models to GLB in Blender or load OBJ with Three.js' OBJLoader before adding them to the first-person weapon rig. Keep the current procedural meshes as fallbacks.

### 3. Quaternius — Stylized Nature MegaKit

- Pack page: https://quaternius.com/packs/stylizednaturemegakit.html
- Recommended for improving the tree line, rocks, plants, and terrain dressing without changing the map layout. Check the pack's displayed license and included formats when downloading.

### 4. Polyy.AI — 3D Zombies Pack (optional higher-detail alternative)

- Pack page: https://polyyai.itch.io/3d-zombies-pack
- The itch page describes 16 rigged GLB zombies, PBR textures, and five clips per character (idle, shamble, drag, reach, and attack). The page states CC0 1.0 and lists a 75 MB ZIP. It also discloses AI-assisted graphics.
- This is an optional alternative to the Quaternius zombie style; do not combine both styles indiscriminately.

## License and provenance rules

- Do not download, extract, or ship proprietary Call of Duty game models, textures, sounds, or animations. A Zombies-inspired gameplay loop is fine; copied game assets are not required.
- Keep each downloaded archive's original license/readme beside the imported assets.
- Do not repackage a third-party model pack as a standalone asset product. Quaternius' current license summary allows use in personal, educational, and commercial projects, but prohibits redistributing the assets themselves as a standalone pack: https://quaternius.com/license
- Record which individual model is used, its source pack, license, and any modifications before adding it to the published game.

## Three.js integration target

The page currently uses Three.js 0.160.0. The intended import path for animated GLB characters is Three.js' GLTFLoader; use an AnimationMixer per active character (or a shared clip/action setup where safe), and clone skinned rigs with a skeleton-aware clone utility rather than sharing one skeleton across all enemies.

- GLTFLoader guide: https://threejs.org/docs/#examples/en/loaders/GLTFLoader
- AnimationMixer guide: https://threejs.org/docs/#api/en/animation/AnimationMixer
- OBJLoader guide (for the gun pack's OBJ files): https://threejs.org/docs/#examples/en/loaders/OBJLoader

The final published game should keep the procedural fallbacks so a missing or blocked model file never prevents the game from starting.

# Nightfall-Models

Map packages for the first-person view of [Nightfall](https://github.com/DaUnknown-0/Nightfall), one
file per map (`<key>.nf2`). Nightfall downloads them automatically into `BepInEx/nightfall-models`
from the release of this repository whose tag matches its built-in catalogue, and checks every file
against the size and SHA-256 listed there (`catalog.json` here, tag = catalogue version).

Maps: `skeld`, `mira`, `polus`, `airship`, `fungle`, `museum`, `wald`, `park`, `graveyard`, `villa`,
`train`. From `v6` on also the map variants `villa_large`, `wintermanor`, `amberhive`, `amberhive_2f`
(both floors in one package), `krampusmarket`, `glacier` and `polarwinter`.

Every package is built by a script from the map's measured floor plan. All textures are generated;
no sprite, texture or photograph of the game is inside.

## Format

A `.nf2` file is a ZIP archive:

| Entry | Contents |
|---|---|
| `meta.json` | rooms (name, indoor or outdoor, outline), lamps, doors, animations, fog, ambient light, sky |
| `scene.glb` | the geometry with its materials (`lit_` takes the light of the scene, `self_` is always at full brightness, `add_` is added on top) |
| `height.bin` | the height of the walkable floor in a 0.1 unit grid |
| `tex/<n>.dds` | the textures, block compressed |

Coordinates are Among Us world units (x east, y north, z height). A player figure is 1.0 high.

Limits per package: 350,000 triangles, 120 draw calls, 6 colour textures and 4 glow textures, 40 MB.

## Older versions

The tags `v1` to `v4` hold the `.nfm` packages of Nightfall up to 0.4.1, which loads them from
there. From `v5` on the packages are release files and no longer part of the repository itself.

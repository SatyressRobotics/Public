# Threehalves V12 – simplified open model

© 2026 Satyress, Inc.

![Threehalves V12 URDF in a web viewer](screenshot.PNG)

| File | What it is |
|---|---|
| `threehalves_v12.glb` | Rigged model (black scheme; armature + skinned meshes). **Draco-compressed:** your loader needs the Draco decoder (e.g. three.js `DRACOLoader`; Blender's glTF importer has it built in). |
| `threehalves_v12_beige.blend`, `threehalves_v12_black.blend` | Same rigged model as Blender files (Blender 4.3), in the two color schemes: beige shells with dark anodized aluminium, or black shells with raw aluminium. |
| `urdf/threehalves_v12.urdf` | Simplified URDF, 37 links / 36 joints. Visual meshes are OBJ, collision meshes are one convex STL per link, under `urdf/meshes/`. Keep the folder structure. |

Notes:
- Units are meters and radians.
- Torso pitch is a closed 4-bar linkage, which URDF can't represent directly. `torso_pitch` drives the crank; the coupler carrying the torso, the lower link and the actuator follow through `<mimic>` joints fitted to the real linkage (torso within about 1 mm). The `torso_pitch` value is the crank angle: −12…+10° is about +4.7…−5.8° of torso pitch.
- We are sharing this for fun and research, if you have some commercial use in mind reach out to us at info@satyress.com

## License

Threehalves V12 model by Satyress, Inc. is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See `LICENSE.txt`.

Attribution when reusing: "Threehalves V12 by Satyress, Inc., CC BY-NC-SA 4.0".

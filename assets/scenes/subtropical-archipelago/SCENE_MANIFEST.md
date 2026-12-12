# Subtropical Archipelago — Scene Manifest

> Package status: specification recorded; binary scene asset and rendered preview are not yet present in this repository.

## Intended files

| File | Purpose | Status |
|---|---|---|
| `inrealm_subtropical_archipelago_v2.glb` | glTF 2.0 binary scene | Awaiting source file |
| `preview.png` | Rendered scene overview | Not rendered |
| `README.md` | Package overview and constraints | Present |

## Scene specification

- Scene type: realistic subtropical archipelago.
- Main island footprint: approximately 400 m × 300 m.
- Secondary islands: 9.
- Reserved building parcel: 64 m × 64 m (4,096 m²), level ground.
- Water: excluded from the scene asset. Water surfaces, elevations, and layer counts are configured by the InRealm backend.
- Intended use: load as a local InRealm scene in the SL Hybrid Viewer.

## Acceptance checks before release

1. Open the GLB in a glTF viewer and verify that it loads without errors.
2. Confirm that the 64 m × 64 m building parcel is level and unobstructed.
3. Confirm that island meshes and vegetation are separate editable scene objects where intended.
4. Confirm that no water geometry is baked into the scene.
5. Render and commit an overview screenshot.
6. Record file size, dimensions, object count, and asset license/source notes.

This manifest is descriptive only; it is not a substitute for the GLB or preview image.

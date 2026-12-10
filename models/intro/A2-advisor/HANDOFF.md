# A2 Advisor — Engineer handoff

Ticket #715 (epic #705 First Crown). Look approved by Michael, Dec 10, 2026, 3:30 PM CT: "Approve the A2 advisor look". Frozen as-is (see `FROZEN.md`).

## Published version

- Repo: `rwsmw6pwsv-art/ae-models-extra`
- Tag: **PENDING** · Commit: **PENDING**
- Wire from the tag, not from the staging paths below.

## Files

| LOD | Staging path | Path in tag | Bytes | SHA-256 | Tris |
|---|---|---|---:|---|---:|
| 0 | `/workspace/assets/intro-705/A2-advisor/glb/final/advisor_lod0.glb` | `models/intro/A2-advisor/advisor_lod0.glb` | 149,588 | `2aa45241ad6621a9f1d66e3999f24a6151df2021457ee50058b37e981c12ef9f` | 1,488 |
| 1 | `/workspace/assets/intro-705/A2-advisor/glb/final/advisor_lod1.glb` | `models/intro/A2-advisor/advisor_lod1.glb` | 73,356 | `db4d6e88076768458eb8c155953aa4ad3bfbb5febcc4f887c085500781098d14` | 744 |
| 2 | `/workspace/assets/intro-705/A2-advisor/glb/final/advisor_lod2.glb` | `models/intro/A2-advisor/advisor_lod2.glb` | 40,244 | `c620e05540a5dca2d20b68bb6e68544af98f2d0f15e38534bdd7c25f58dde7e3` | 371 |

Packed with meshopt + WebP (`EXT_meshopt_compression`, `EXT_texture_webp`, `KHR_mesh_quantization`). Textures: base 1024 on LOD0, 512 on LOD1, 256 on LOD2.

## Naming, scale, pivot

- One shared model for all 13 empires (no per-empire trims).
- glTF 2.0, Y up, +Z front (same convention as the Kings).
- Scale: authored at the King scale, final scale 0.88, about 1.67 m tall (HeadTop_End joint at 1.61 m). 1 unit = 1 m.
- Pivot: ground centre under the character (feet on y = 0).
- Node names: root `target_character` -> `chief_mesh` (skinned mesh) and `mixamorig:Hips`.

## Skeleton and clips

- 26 joints, the same extra-v13 King skeleton (25 Mixamo body joints + `headfront`), bound in the raw T-pose, so the King clip set plays without retargeting.
- Joints: mixamorig:Hips, Spine, Spine1, Spine2, Neck, Head, HeadTop_End, headfront, LeftShoulder, LeftArm, LeftForeArm, LeftHand, RightShoulder, RightArm, RightForeArm, RightHand, LeftUpLeg, LeftLeg, LeftFoot, LeftToeBase, LeftToe_End, RightUpLeg, RightLeg, RightFoot, RightToeBase, RightToe_End.
- The Advisor GLBs contain **no clips**. Clips come from the King clip file (`models/kings/king_clips.glb` in ae-models-extra; source `rig/king_clips_extra_v13.glb`, 66 animations, 63 named).
- Cut-scene set checked for her: Idle_02, Walking, Running, Victory, Roar, Step_Back, Hit_Light, Chest_Pound_Taunt, Cautious_Crouch_Walk_Backward. Review videos: Idle_02, Walking, Victory.
- Known limits: LOD2 is a distant silhouette only. Hips-height clips (Kneel, Dead, Executed, Arise) float or sink because her hips are about 6 cm lower than the clip skeleton. Combat clips push the arms through the capelet.

## Not in this handoff

- A7 close-up face crop (separate, later work).

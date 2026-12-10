# A2 Advisor — FROZEN

- **Frozen:** Thu Dec 10, 2026 (CT), as approved, no changes.
- **Michael's approval (Dec 10, 2026, 3:30 PM CT, relayed by COO):** "Approve the A2 advisor look".
- The A7 talking-head close-up face crop is separate, later work and is **not** part of this freeze.
- Staging folder: `/workspace/assets/intro-705/A2-advisor/`. Engineer wires from the published tag (see HANDOFF.md), not from staging.

## Files (packed LODs, meshopt + WebP)

| File | Bytes | SHA-256 | Tris |
|---|---:|---|---:|
| `glb/final/advisor_lod0.glb` | 149,588 | `2aa45241ad6621a9f1d66e3999f24a6151df2021457ee50058b37e981c12ef9f` | 1488 |
| `glb/final/advisor_lod1.glb` | 73,356 | `db4d6e88076768458eb8c155953aa4ad3bfbb5febcc4f887c085500781098d14` | 744 |
| `glb/final/advisor_lod2.glb` | 40,244 | `c620e05540a5dca2d20b68bb6e68544af98f2d0f15e38534bdd7c25f58dde7e3` | 371 |

## LODs

| LOD | Tris | Verts | Packed |
|---|---:|---:|---:|
| 0 | 1,488 | 3,519 | 146.1 KiB |
| 1 | 744 | 1,428 | 71.6 KiB |
| 2 | 371 | 875 | 39.3 KiB |

Rig: 26-joint extra-v13 King skeleton (25 Mixamo body joints + `headfront`). The GLBs carry no animation clips; clips come from the King clip file `king_clips_extra_v13.glb` (66 animations, 63 named).

Source notes: `NOTES.md`.

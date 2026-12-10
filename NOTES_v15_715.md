# ae-models-extra v15 — #715 intro art A2 Advisor and A3 tribal city dressing

Michael approved both looks on Thu Dec 10, 2026, 3:30 PM CT (relayed by COO):
- "Approve the A2 advisor look"
- "Approve A3 city dressing with the cone-topper and bright-bone fixes"

COO OK'd publishing both as a new additive version in this repo (COO has standing authority for additive versions here).

Nothing in this tag overwrites or moves earlier files or tags. v8 stays reserved for #142.

## Paths (new)

- `models/intro/A2-advisor/advisor_lod{0,1,2}.glb` — packed Advisor, 1,488 / 744 / 371 tris, 26-joint extra-v13 King skeleton, no clips in the file
- `models/intro/A2-advisor/FROZEN.md`, `HANDOFF.md`
- `models/intro/A3-city-dressing/<piece>/<piece>[_<set>]_lod{0,1,2}.glb` — 318 packed GLBs, 15 pieces, 13 empire sets + shared `neutral` set
- `models/intro/A3-city-dressing/MANIFEST.json` — sizes, origins, tris, bytes, SHA-256 per file
- `models/intro/A3-city-dressing/FROZEN.md`, `HANDOFF.md`

## A3 rev 3 changes vs rev 2

1. `gate_sign` and `palisade_dressing` emblem toppers: rev 1 toppers -> rev 2 carved weathered-wood toppers.
2. `bone` atlas cell aged: base (222, 212, 188) -> (158, 147, 126).

## Wiring

Engineer wires from this tag, not from staging paths. Open questions and defaults are in `models/intro/A3-city-dressing/HANDOFF.md`.

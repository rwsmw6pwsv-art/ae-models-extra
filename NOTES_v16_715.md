# ae-models-extra v16 — #715 A3 gate_banner shortened

Michael's OK, Thu Dec 10, 2026, 5:29 PM CT (relayed by COO): "Shorten the gate banner so the door shows". Engineer's report: in PR #876 (ruby-stone-lion-giant, wired from v15) the `gate_banner` covers most of the `gate_large` door until the first ram hit.

Additive: a new commit and the new tag v16. No earlier tag is moved or deleted; no force-push. v8 stays reserved for #142.

## What changed (42 files, same paths as v15, so they replace the v15 files in this tag)

`models/intro/A3-city-dressing/gate_banner/gate_banner_<set>_lod{0,1,2}.glb` for the 14 sets (13 empires + `neutral`).

- Banner size 1.04 x 1.195 x 0.101 -> 1.04 x 0.715 x 0.101 (cloth length 1.0 -> 0.52 native units). Width, band layout, colours, atlas, pennant notch, beam, tassels and the mount point (beam centre = origin) are unchanged. Triangles unchanged (260 / 92 / 48).
- Placement in PR #876: beam centre at 0.86 x gate height (1.217 native on `gate_large`), z = gate face + 0.02. Lowest banner point above the gate base: 0.057 -> 0.537.
- Door visibility on the live `gate_large` (opening x +-0.275, y 0 to 0.732): visible height below the pennant tip **7.8% -> 73.3%** (23.5% -> 89.2% below the hem corners; 17.2% -> 80.6% of the opening area).

## Also updated (bookkeeping only)

- `models.manifest.json`: the 42 `gate_banner` entries keep their path and orientation; only their `note` text says v16. No entries added or removed.
- `models/intro/A3-city-dressing/MANIFEST.json`, `FROZEN.md`, `HANDOFF.md`: new hashes and the v16 section.

## Unchanged

Every other file (276 A3 GLBs including `gate_banner_furled`, A2 Advisor, all earlier models) is byte-identical to v15.

## Repo size

Working tree about 54 MB, `.git` about 38 MB before this tag (already over 50 MB). v16 adds 42 small replacement files (about 2.6 MB packed; git stores them as new blobs, the v15 blobs stay in history for the v15 tag).

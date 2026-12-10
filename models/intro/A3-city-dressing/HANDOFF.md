# A3 Tribal city dressing — Engineer handoff (rev 3)

Ticket #715 (epic #705 First Crown). Michael, Dec 10, 2026, 3:30 PM CT: "Approve A3 city dressing with the cone-topper and bright-bone fixes". Frozen after those two fixes (see `FROZEN.md`).

## Published version

- Repo: `rwsmw6pwsv-art/ae-models-extra`
- Tag: **v15** (annotated tag object `f42a2c69e761232134dd7eab762f5d4ce3ec6292`) · Commit: `983ef8c25f216a1759f4aa4d9b45f39c392e8d62` · **v16 supersedes the 42 gate_banner files, see below**
- The copy of this HANDOFF inside the v15 commit still says PENDING, because a commit cannot contain its own SHA. This staging copy is the one with the tag and SHA filled in.
- Wire from the tag, not from the staging paths below.

## v16 update (Dec 10, 2026): gate_banner shortened

- Engineer reported (PR #876, wired from v15) that `gate_banner` covers most of the `gate_large` door until the first ram hit. Michael OK'd the fix Dec 10, 2026, 5:29 PM CT (via COO): "Shorten the gate banner so the door shows".
- **New tag v16** (additive; v15 and every earlier tag are unchanged). Tag / commit SHA: see the staging copy of this file or `git rev-parse v16 v16^{}` (a commit cannot contain its own SHA).
- Changed: only `models/intro/A3-city-dressing/gate_banner/gate_banner_<set>_lod{0,1,2}.glb` (14 sets x 3 LODs = 42 files, **same paths**, replace the v15 files). Every other GLB in the tag is byte-identical to v15.
- Banner box 1.04 x 1.195 x 0.101 -> **1.04 x 0.715 x 0.101** (cloth length 1.0 -> 0.52). Width, bands, colours, pennant notch, beam, tassels and the **mount point (beam centre, origin) are unchanged**, so no placement change: with the PR #876 layout (beam centre at 0.86 x gate height) the lowest point of the banner is at 0.537 native units above the gate base (was 0.057).
- Door visibility on the live `gate_large` opening (x +-0.275, y 0..0.732): 7.8% -> 73.3% of the opening height visible below the pennant tip (23.5% -> 89.2% below the hem corners; 17.2% -> 80.6% of the opening area).
- `gate_banner_furled` is unchanged (its roll hangs 0.13 below the beam, above the lintel). The unfurl (furled -> banner) now ends at the shorter cloth; scale the banner in Y from the roll as before.
- New hashes: `FROZEN.md` / `MANIFEST.json` (this folder). Tris unchanged: 260 / 92 / 48.
- If the PR #876 fixture `introArtV15.json` stores sizes or hashes for `gate_banner`, update them from `MANIFEST.json` (gate_banner native size 1.04 x 0.715 x 0.101).

## Files and naming

- Staging: `/workspace/assets/intro-705/A3-city-dressing/out/<piece>/<piece>[_<set>]_lod{0,1,2}.glb` (318 packed GLBs, meshopt + WebP).
- In the tag: `models/intro/A3-city-dressing/<piece>/<piece>[_<set>]_lod{0,1,2}.glb`, same file names.
- Per-empire pieces carry the empire id (`mayan`, `tartaria`, `lumuria`, `cape`, `sahul`, `thule`, `alaska`, `atlantis`, `asgard`, `eldorado`, `siberia`, `sumer`, `egypt`). The shared set is `neutral`.
- Shared-only pieces have no set in the name, e.g. `brazier_lod0.glb`.
- Per-file SHA-256, bytes and tris: `FROZEN.md` and `MANIFEST.json`.

## Scale, units, axes, pivot

- Units: in-game wood city native units (same as `CITY_NATIVE`; live `wall_large` = 1.903 x 1.128 x 0.301).
- glTF 2.0, Y up, +Z front.
- Pivot / origin per piece is in the table below (ground centre, or the mount plane).

| Piece | Sets | Files | LOD0 tris | LOD1 tris | LOD2 tris | Size l x h x t | Origin / pivot |
|---|---|---:|---|---|---|---|---|
| `totem` | per-empire (13) + shared | 42 | 897-1360 | 572-852 | 338-574 | 0.527 x 1.031 x 0.361 | ground centre of the stone plinth |
| `banner_pole` | per-empire (13) + shared | 42 | 324 | 177 | 98 | 0.497 x 1.41 x 0.28 | ground centre of the base |
| `banner_pole_torn` | per-empire (13) + shared | 42 | 218 | 151 | 114 | 0.508 x 1.41 x 0.562 | ground centre of the base |
| `gate_sign` | per-empire (13) + shared | 42 | 571-1034 | 431-808 | 302-562 | 1.02 x 0.846 x 0.209 | y=0 = bottom of the two posts (the mount plane) |
| `palisade_dressing` | per-empire (13) + shared | 42 | 850-1690 | 612-1320 | 518-1226 | 1.903 x 0.655 x 0.3 | y=0 = underside of the base beam (the mount plane) |
| `emblem_post` | per-empire (13) + shared | 42 | 378-758 | 274-510 | 162-398 | 0.2 x 0.639 x 0.242 | ground centre of the footing |
| `gate_banner` | per-empire (13) + shared | 42 | 260 | 92 | 48 | 1.04 x 1.195 x 0.101 | beam centre = the mount point; banner hangs down -Y |
| `gate_banner_furled` | shared only (neutral) | 3 | 138 | 100 | 63 | 1.04 x 0.172 x 0.127 | beam centre = the mount point; roll hangs just under it |
| `gate_sign_broken` | shared only (neutral) | 3 | 218 | 186 | 174 | 1.104 x 0.086 x 0.578 | ground centre |
| `name_board` | shared only (neutral) | 3 | 252 | 112 | 72 | 0.73 x 0.372 x 0.067 | y=0 = bottom of the board |
| `name_board_burned` | shared only (neutral) | 3 | 210 | 130 | 114 | 0.73 x 0.372 x 0.067 | y=0 = bottom of the board |
| `stake_barricade` | shared only (neutral) | 3 | 296 | 186 | 66 | 1.3 x 0.492 x 0.558 | ground centre |
| `brazier` | shared only (neutral) | 3 | 184 | 68 | 61 | 0.342 x 0.398 x 0.26 | ground centre |
| `torch_post` | shared only (neutral) | 3 | 104 | 76 | 44 | 0.16 x 0.97 x 0.16 | ground centre of the footing |
| `throne_dais` | shared only (neutral) | 3 | 312 | 164 | 84 | 1.035 x 0.818 x 0.833 | ground centre of the dais |

## Per-empire vs shared

- Per-empire (7 pieces x 14 sets): totem, banner_pole, banner_pole_torn, gate_sign, palisade_dressing, emblem_post, gate_banner.
- Shared (8 pieces): gate_banner_furled, gate_sign_broken, name_board, name_board_burned, stake_barricade, brazier, torch_post, throne_dais.
- The per-empire pieces also have a `neutral` shared set (pale undyed banner, generic carved finial) for the shared clips.

## Rev 3 changes

- `gate_sign` and `palisade_dressing` toppers are now the rev 2 carved weathered-wood toppers.
- `bone` atlas cell aged: base (222, 212, 188) -> (158, 147, 126).
- All 318 file hashes differ from rev 2 because each GLB embeds its atlas.

## Open questions from NOTES.md section 7 (with defaults)

1. **Kunlun colour.** NAMES.md gives blue `#3b82f6`, flavour line says red banners. Default: blue empire banner, red tribal pennants and horsetails.
2. **Per-empire vs shared in clips.** Default: clips C1 / C6 use the shared `neutral` set; the 13 empire sets are for the in-engine M2 siege. If C6 wants the empire colour, use the per-empire `gate_banner` or tint the pale one.
3. **Hall pieces** (throne_dais, brazier, name_board, name_board_burned). Default: keep; drop them if Designer's #144 hall dressing supplies a throne and braziers.
4. **Not in A3:** per-empire building flavour (longhouses, tents, canoes, horse herds). Default: not built; follow-up only if asked.
5. **Squad banners** are in-engine UI markers. Default: not part of A3.
6. **Fire is VFX.** Default: flame VFX at brazier (0, 0.40, 0) and torch_post (0, 0.97, 0).
7. **Mount anchors.** Default: gate_sign posts on the gate top (gate_large h 1.415, gate_small 1.357); palisade_dressing on the wall top (wall_large 1.128, wall_small 1.107); gate_banner beam under the lintel. Engineer to confirm in engine.
8. **Load size.** Atlas is embedded in every file (~55 KiB of 62-89 KiB at LOD0). Default: keep the 1024 atlas; a 512 LOD0 atlas would roughly halve set size.
9. **Detail headroom.** Default: keep carved detail as built. Note: palisade_dressing LOD0 is over ~1.5k tris on 4 sets (atlantis 1690, eldorado 1642, alaska 1570, tartaria 1522); carved detail d=0 on the palisade toppers would bring them to 1198 / 1174 / 1414 / 1222.
10. **Naming.** Default: empire ids in file names; shared set = `neutral`.

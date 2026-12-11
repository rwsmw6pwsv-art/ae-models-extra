# A7 Talking-head portraits - Engineer handoff

Ticket #715 (epic #705 First Crown), wiring issue #860 (R2.32). Michael, Dec 10, 2026, 7:26 PM CT (relayed by COO): "Approve all 16 portraits with the dark glow backdrop". Frozen (see FROZEN.md).

## Published version

- Repo: rwsmw6pwsv-art/ae-models-extra
- Tag: **v19** (annotated), additive on top of v18 (15f8677). The copy of this HANDOFF inside the commit cannot contain its own SHA; the staging copy and the publish report carry the tag object and commit SHAs.
- Wire from the tag, not from the staging paths. The game stays private; Michael's integration OK is still needed before wiring.

## Files

Flat folder models/intro/A7-talking-heads/ in the tag:

| File (staging) | Path in tag | Bytes | SHA-256 | Speaker |
|---|---|---:|---|---|
| out/portraits/advisor.jpg | models/intro/A7-talking-heads/advisor.jpg | 54199 | `4e06c8dd84651ce4beb32b18f8d45068851ec09afa2de7afc15e5d4665a2d67d` | advisor |
| out/portraits/chief_asgard.jpg | models/intro/A7-talking-heads/chief_asgard.jpg | 86672 | `f410ac151deefe0905f28c3f422b71cfd4c8074b887fc769684b6dea8fedb5e5` | chief / asgard |
| out/portraits/chief_eldorado.jpg | models/intro/A7-talking-heads/chief_eldorado.jpg | 81010 | `68775a6184ca670f726d6d8f819f4d282cb4c997a6b02faf55cbb012aa1a063f` | chief / eldorado |
| out/portraits/chief_mayan.jpg | models/intro/A7-talking-heads/chief_mayan.jpg | 81041 | `ea785c7c0a90ac78799f3c359ee6725438df805ab8da6c2c9a45117db0aca18c` | chief / mayan |
| out/portraits/chief_tartaria.jpg | models/intro/A7-talking-heads/chief_tartaria.jpg | 80912 | `6748f144808c8d5e46c4205be98fb75829f21f62f5513f93d64b884ba0dfcf60` | chief / tartaria |
| out/portraits/chief_siberia.jpg | models/intro/A7-talking-heads/chief_siberia.jpg | 79399 | `e06c161b24ec6141dfa4bdb75ded317e50ff12e283683a8a11c747760378617f` | chief / siberia |
| out/portraits/chief_lumuria.jpg | models/intro/A7-talking-heads/chief_lumuria.jpg | 79995 | `90ba62f0a56eb555d17ce6a7b091e853327c7e437f550c7db381a270efe456a8` | chief / lumuria |
| out/portraits/chief_egypt.jpg | models/intro/A7-talking-heads/chief_egypt.jpg | 80049 | `d103130a3d2cc9f0b77b5d512d57ef72fc680753d1ae17dcf82bbb5e78efaaf0` | chief / egypt |
| out/portraits/chief_sumer.jpg | models/intro/A7-talking-heads/chief_sumer.jpg | 79453 | `27bac508d185a3789ab4d44bb04b97c7e098d4102d2bea70288d959c946ff948` | chief / sumer |
| out/portraits/chief_cape.jpg | models/intro/A7-talking-heads/chief_cape.jpg | 80891 | `b9022b9d2a17788ef6eb92d294738717b3b1c614eefbe5829a89f3084a8e1f94` | chief / cape |
| out/portraits/chief_sahul.jpg | models/intro/A7-talking-heads/chief_sahul.jpg | 84394 | `84848dc86e228d50d6de4c1da142f61489056557d59ccd34c8ba9c31b1f1aab9` | chief / sahul |
| out/portraits/chief_thule.jpg | models/intro/A7-talking-heads/chief_thule.jpg | 80801 | `911659e71d8197a6f97ead7b94aad6b92ca3a3cacae5dfeb2a0a3f0da8726102` | chief / thule |
| out/portraits/chief_alaska.jpg | models/intro/A7-talking-heads/chief_alaska.jpg | 78915 | `47f7a0e2cdb2402415e418207811f9a7989da737cfbcbd04f4ec8c6a2e12cb77` | chief / alaska |
| out/portraits/chief_atlantis.jpg | models/intro/A7-talking-heads/chief_atlantis.jpg | 81817 | `691def27b2ea1c994e06191e32dcde5487eef021c07428f140ff79970445b47a` | chief / atlantis |
| out/portraits/patrol_captain.jpg | models/intro/A7-talking-heads/patrol_captain.jpg | 60684 | `060e8108dfbe8984506c9e2ede8b3a28fffb74af62151eaec7fb877a76c55de4` | patrol_captain |
| out/portraits/messenger.jpg | models/intro/A7-talking-heads/messenger.jpg | 51961 | `0fef708e582c38f75f967e5275cc60193b748ccc5b6f7e71bb64db049a20ab58` | messenger |
| out/portraits.json | models/intro/A7-talking-heads/portraits.json | 6561 | `0a038c52e2d5c4e1d7d30c226184a95d3b49947fd92e024239729b97c5567e16` | (manifest) |

## Use

- **Sizes:** 540x810 (2:3), the same as the King cards (public/map/kings/*.jpg). Reuse the King-card frame/crop CSS. No frame is baked in; the mockup frame is a 1px gold hairline with a 6px radius.
- **Bust crop:** the talking-head bust is 92x116 (4:5, CSS cover, centre). Every head sits inside the centre 4:5 band (rows 68-742), so the existing crop works. The mission-card side (210 px wide) and the 48x48 HUD chip also crop from the centre.
- **Map:** portraits.json lists speaker, empire id, name, title and file. Empire ids are the same as KING_SRC keys: asgard, eldorado, mayan, tartaria, siberia, lumuria, egypt, sumer, cape, sahul, thule, alaska, atlantis. Suggested path map: advisor -> advisor.jpg, messenger -> messenger.jpg, patrol_captain -> patrol_captain.jpg, chief + empire -> chief_<empire>.jpg.
- **Titles:** all Chiefs carry the title "Chief" except thule ("Jarl"). The Shangri-La leader (lumuria, Maruvai the Storm-Drummer) is a Chief in portraits.json; the portrait is the shared male Chief model, as Michael asked.
- **Fallback:** a missing portrait falls back to the placeholder (AC 2 of #860).
- **Names on the plates:** Ysmae, Keeper of Oaths; the 13 Chief names are in portraits.json (NAMES.md, approved Dec 2).
- JPEG q90, progressive, sRGB. No engine tint is needed.

# Raid art Pack 1 - raid ground tiles + sky - sizes (v22)

All files are WebP, RGB, no alpha. Sizes in bytes.

| folder | files | bytes | dimensions |
|---|---:|---:|---|
| ground/neutral/ | 12 | 475,684 | 5 x 1024x1024, 7 x 512x512 |
| ground/sand/ | 12 | 494,490 | 5 x 1024x1024, 7 x 512x512 |
| ground/forest/ | 12 | 497,940 | 5 x 1024x1024, 7 x 512x512 |
| ground/jungle/ | 12 | 468,744 | 5 x 1024x1024, 7 x 512x512 |
| ground/snow/ | 12 | 561,042 | 5 x 1024x1024, 7 x 512x512 |
| sky/ | 5 | 88,396 | 2048x1024 |
| **total WebP** | **65** | **2,586,296** | budget 2,600,000 |

Each theme folder has 5 albedo tiles at 1024 (grass, road, riverbank, crops, burnt), the same 5 at 512 (`_512`), and 2 tangent-space normals at 512 (grass_normal_512, road_normal_512).
Encoding: albedo WebP q68, normals q40, sky q70 (Pillow/libwebp, method 6). specs.json (16,637 bytes) holds the theme mapping, fog, encoding and engineer notes.

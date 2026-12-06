# Typing prior for key mapping (2026-12-06)

**Goal:** the keys a passage gets should use the typing muscle memory a player already has. Home row first (`A S D F` / `J K L ;`), then the adjacent top row, then the bottom row, and the number row last. The most-played notes go on the best keys. Pitch still rises left to right.

## Why columns happened
Both mappers treated "compact" as compact in **x**. The keys sorted by x interleave the rows (`1 Q A 2 Z W S 3 …`). So a few-note passage landed on a vertical stack under one finger (e.g. `1 2 Q A`, `7 8 Y U H J N`). The whole-song slice mapper (`mapPlan`) also let the rank search scramble pitch order (`4 S X E 1 D …`).

## Change (L3+, the multi-row levels; L0–L2 unchanged)
- `TYPING_PRIOR` in comfort.js sets a per-key cost: row cost (home 0, top 1.0, bottom 1.6, number 3.0), plus finger weight × lateral reach from the finger's home key. It uses the same geometry and finger weights as the comfort model. A stacking cost (0.5 per key already under that finger) sets `typingKeyOrder`, so keys spread across the four finger columns before a second key goes under one finger.
- `typingKeySetWeighted` is the frequency optimizer. From the first n+3 typing-order keys it picks n keys in keyboard order for the n ascending pitches, minimizing Σ plays(pitch)·cost(key) (an order-preserving DP). Frequent notes take the home row; rare notes take the reach.
- Note maps (`segmentMap`): each page holds only its own pitches on the typing keys (sparse, not a chromatic run over every key). A page also carries the pitches of chords assigned to it and the notes inside the auto-shift lead, so nothing the old chromatic page covered gets lost.
- Slice layout (`mapPlan`): it uses the same weighted typing key set with ascending pitch order, instead of the rank search over x-sorted keys.
- The δ>ρ>ω ordering, sameFinger=0 and redirect=0 are untouched. Inversions are still avoided: pitch runs left to right.

## 4-note-per-hand passage (C D E F left, G A B C right)
| level | before L | before R | after L | after R |
|---|---|---|---|---|
| L5 | `C F T G` | `N J I K` | `A S D F` | `J K L ;` |
| L7 | `D C F 5` | `H N J 8` | `A S D F` | `J K L ;` |

Slice layout, 6-note melody: L7 `Y H 7 N U J` → `J I K O L ;`.

## Passage examples (note maps, keys used by each map in pitch order, low→high)

**gymnopedie-1 L5**

| hand/map | before | after |
|---|---|---|
| L1 | `W X C F T G` | `Q A S D R F G` |
| L2 | `A W S E C R F V G` | `A W E D R F T G` |
| L3 | `A W X E C F V G` | `Q A S E D R F T G` |
| R1 | `Y N U J M K , O L P '` | `H U J I K , O L P ; '` |
| R2 | `Y N U J M K , O L P` | `H U J I K L . P ; '` |

**gymnopedie-1 L7**

| hand/map | before | after |
|---|---|---|
| L1 | `W 3 D C F 5 T 6` | `Q A S D R F T G` |
| L2 | `Q 2 W S 3 X D C R 5 T G B` | `Q A W S 3 X E D C R F V T G` |
| R1 | `Y 7 N U J M I K 9 O . P ;` | `Y H N U J M I K O L . P ;` |
| R2 | `Y 7 N U J M I K 9 O` | `H J I K O L . P ; / '` |

**fur-elise L5**

| hand/map | before | after |
|---|---|---|
| L1 | `A E D C V T G B` | `Q A S D C R F G` |
| L2 | `Q A W X E C R F V T G` | `A Z W S E D R F V T G` |
| L3 | `Q Z W X G B` | `A S E D R F` |
| R1 | `Y U M K , O L . P ; / '` | `Y H N U J M I K O L . P ;` |
| R2 | `Y H N U J M I K , O L . P ; / '` | `U J I K , O L . P ; / '` |
| R3 | `Y H N U J M I K , O L . ; '` | `Y H U J M I K O L . P ; / '` |

**fur-elise L7**

| hand/map | before | after |
|---|---|---|
| L1 | `A 3 X E R F 5 V T` | `Q A W S X E D F T G` |
| L2 | `1 A W 3 E D C R F 5 V T 6` | `W S 3 X E D C R F G` |
| L3 | `A Z S 3 E T G` | `A W S E D R F T G` |
| R1 | `Y N J 8 M I K 9 , O L 0 . ;` | `Y H 7 N U J 8 M I K , O L 0 . ;` |
| R2 | `Y H 7 N U J 8 M I K 9 , O L 0 P ;` | `7 N K , O L 0 . P` |
| R3 | `Y H 7 N U J 8 M I K 9 , O L 0 . ; '` | `H N U J 8 M I K 9 , O L 0 . P ; / '` |

**prelude-in-c L5**

| hand/map | before | after |
|---|---|---|
| L1 | `Q X E D C V T B` | `A S E D C R F G` |
| L2 | `Q A Z W X E D C R F T B` | `Z W S X E D C R F T G` |
| R1 | `Y U M K , O L P ; / '` | `H U J K , O L . P ; '` |
| R2 | `Y H U M I K , L . ; '` | `H U J I K O L P ; / '` |

**prelude-in-c L7**

| hand/map | before | after |
|---|---|---|
| L1 | `A 3 X E D R F V T G 6` | `A Z W S X E D F T G` |
| L2 | `A Z S 3 E D 4 C R F V G` | `S X E D C R F T G` |
| R1 | `Y N J M I K 9 O L 0 . P ;` | `Y H U J M I K 9 , O` |
| R2 | `Y H 7 N U J M K 9 , O 0 . ; '` | `H N U J M I K O L P ; / '` |

**clair-de-lune L5**

| hand/map | before | after |
|---|---|---|
| L1 | `Q X D F T B` | `A W E D F G` |
| L2 | `Q Z W S E D R F V T G B` | `Q A Z W S E D C R F T G` |
| L3 | `Q A Z W S X E D C R F V T G B` | `Q A Z W S X E D C R F V T G B` |
| R1 | `Y H U J M I K , L . P ; '` | `Y H N U J M I K L . P ; '` |
| R2 | `Y H N U J M I K , O L . P ; / '` | `Y H N U J M I K , O L . P ; / '` |
| R3 | `Y H N U M I K , L . '` | `H N U J K O L P ; / '` |

**clair-de-lune L7**

| hand/map | before | after |
|---|---|---|
| L1 | `Q S 3 X 4 R 5 V G 6 B` | `Q A Z W S E D R F T G` |
| L2 | `1 Q 2 Z W S 3 X E D 4 C R F 5 V T G 6 B` | `1 Q A Z W S 3 X E D 4 C R F 5 V T G B` |
| L3 | `1 Q 2 Z W S 3 X D 4 C R 5 V 6 B` | `Q A 2 Z W S X E D C R F 5 V T G B` |
| R1 | `Y H N U J 8 M I 9 , O L . ;` | `Y H N U J 8 M I K , O L . P ; /` |
| R2 | `Y H 7 N U J 8 M I K 9 , O 0 P ; '` | `Y H 7 N U J M I K , O L . P ; / '` |
| R3 | `Y 7 N U J 8 M K 9 , O 0 . '` | `H N U J M I K , O L P ; / '` |


## Row share of played notes, all 13 built-in songs

```
=== forced note maps L3
fur-elise            pages ->pages  play  471-> 471/ 905 | before home 54% top 46% bot  0% num  0% | after home 57% top 43% bot  0% num  0%
pathetique-2         pages ->pages  play  350-> 352/1629 | before home 66% top 34% bot  0% num  0% | after home 64% top 36% bot  0% num  0%
clair-de-lune        pages ->pages  play  351-> 350/1468 | before home 64% top 36% bot  0% num  0% | after home 66% top 34% bot  0% num  0%
gymnopedie-1         pages ->pages  play  110-> 110/ 282 | before home 58% top 42% bot  0% num  0% | after home 90% top 10% bot  0% num  0%
prelude-in-c         pages ->pages  play  424-> 424/ 549 | before home 76% top 24% bot  0% num  0% | after home 82% top 18% bot  0% num  0%
chopin-nocturne-eb   pages ->pages  play  428-> 428/1242 | before home 39% top 61% bot  0% num  0% | after home 77% top 23% bot  0% num  0%
fantaisie-impromptu  pages ->pages  play 1614->1614/3014 | before home 74% top 26% bot  0% num  0% | after home 55% top 45% bot  0% num  0%
mozart-k545          pages ->pages  play  723-> 723/1288 | before home 63% top 37% bot  0% num  0% | after home 67% top 33% bot  0% num  0%
traumerei            pages ->pages  play  123-> 123/ 339 | before home 60% top 40% bot  0% num  0% | after home 85% top 15% bot  0% num  0%
entertainer          pages ->pages  play  781-> 781/2621 | before home 75% top 25% bot  0% num  0% | after home 78% top 22% bot  0% num  0%
maple-leaf-rag       pages ->pages  play  796-> 796/2566 | before home 69% top 31% bot  0% num  0% | after home 88% top 12% bot  0% num  0%
easy-winners         pages ->pages  play  833-> 833/2524 | before home 79% top 21% bot  0% num  0% | after home 70% top 30% bot  0% num  0%
solace               pages ->pages  play  727-> 727/2164 | before home 65% top 35% bot  0% num  0% | after home 68% top 32% bot  0% num  0%
=== forced note maps L5
fur-elise            pages ->pages  play  884-> 885/ 905 | before home 41% top 26% bot 33% num  0% | after home 74% top 19% bot  7% num  0%
pathetique-2         pages ->pages  play 1426->1443/1629 | before home 35% top 31% bot 33% num  0% | after home 47% top 27% bot 27% num  0%
clair-de-lune        pages ->pages  play 1319->1304/1468 | before home 35% top 31% bot 35% num  0% | after home 54% top 23% bot 23% num  0%
gymnopedie-1         pages ->pages  play  238-> 242/ 282 | before home 32% top 32% bot 36% num  0% | after home 70% top 27% bot  3% num  0%
prelude-in-c         pages ->pages  play  548-> 548/ 549 | before home 41% top 29% bot 30% num  0% | after home 66% top 24% bot  9% num  0%
chopin-nocturne-eb   pages ->pages  play 1002->1019/1242 | before home 34% top 34% bot 32% num  0% | after home 59% top 26% bot 15% num  0%
fantaisie-impromptu  pages ->pages  play 2989->2994/3014 | before home 46% top 33% bot 21% num  0% | after home 49% top 32% bot 19% num  0%
mozart-k545          pages ->pages  play 1264->1267/1288 | before home 43% top 29% bot 28% num  0% | after home 45% top 22% bot 33% num  0%
traumerei            pages ->pages  play  309-> 289/ 339 | before home 34% top 32% bot 34% num  0% | after home 58% top 32% bot 10% num  0%
entertainer          pages ->pages  play 2134->2205/2621 | before home 37% top 35% bot 28% num  0% | after home 69% top 14% bot 17% num  0%
maple-leaf-rag       pages ->pages  play 2043->2086/2566 | before home 39% top 33% bot 28% num  0% | after home 45% top 21% bot 34% num  0%
easy-winners         pages ->pages  play 2066->2068/2524 | before home 36% top 29% bot 35% num  0% | after home 39% top 32% bot 29% num  0%
solace               pages ->pages  play 1952->1924/2164 | before home 41% top 32% bot 26% num  0% | after home 50% top 32% bot 18% num  0%
=== forced note maps L6
fur-elise            pages ->pages  play  894-> 905/ 905 | before home 38% top 29% bot 19% num 14% | after home 57% top 27% bot 13% num  3%
pathetique-2         pages ->pages  play 1470->1526/1629 | before home 39% top 17% bot 18% num 25% | after home 26% top 32% bot 29% num 13%
clair-de-lune        pages ->pages  play 1341->1332/1468 | before home 26% top 29% bot 24% num 21% | after home 48% top 24% bot 23% num  5%
gymnopedie-1         pages ->pages  play  249-> 272/ 282 | before home 32% top 29% bot 18% num 21% | after home 59% top 27% bot 13% num  0%
prelude-in-c         pages ->pages  play  549-> 549/ 549 | before home 32% top 20% bot 21% num 27% | after home 54% top 27% bot 15% num  5%
chopin-nocturne-eb   pages ->pages  play 1128->1231/1242 | before home 41% top 23% bot 19% num 18% | after home 47% top 23% bot 22% num  8%
fantaisie-impromptu  pages ->pages  play 2997->2999/3014 | before home 30% top 30% bot 21% num 19% | after home 38% top 25% bot 25% num 12%
mozart-k545          pages ->pages  play 1275->1271/1288 | before home 28% top 27% bot 20% num 25% | after home 38% top 22% bot 26% num 13%
traumerei            pages ->pages  play  301-> 307/ 339 | before home 33% top 23% bot 25% num 19% | after home 45% top 31% bot 20% num  4%
entertainer          pages ->pages  play 2412->2452/2621 | before home 37% top 23% bot 19% num 21% | after home 41% top 22% bot 23% num 14%
maple-leaf-rag       pages ->pages  play 2123->2174/2566 | before home 23% top 22% bot 20% num 34% | after home 30% top 36% bot 21% num 13%
easy-winners         pages ->pages  play 2388->2293/2524 | before home 28% top 34% bot 23% num 15% | after home 39% top 28% bot 25% num  8%
solace               pages ->pages  play 1978->2086/2164 | before home 31% top 24% bot 20% num 25% | after home 37% top 22% bot 26% num 14%
=== forced note maps L7
fur-elise            pages ->pages  play  894-> 905/ 905 | before home 38% top 29% bot 19% num 14% | after home 57% top 27% bot 13% num  3%
pathetique-2         pages ->pages  play 1470->1526/1629 | before home 39% top 17% bot 18% num 25% | after home 26% top 32% bot 29% num 13%
clair-de-lune        pages ->pages  play 1341->1332/1468 | before home 26% top 29% bot 24% num 21% | after home 48% top 24% bot 23% num  5%
gymnopedie-1         pages ->pages  play  249-> 272/ 282 | before home 32% top 29% bot 18% num 21% | after home 59% top 27% bot 13% num  0%
prelude-in-c         pages ->pages  play  549-> 549/ 549 | before home 32% top 20% bot 21% num 27% | after home 54% top 27% bot 15% num  5%
chopin-nocturne-eb   pages ->pages  play 1128->1231/1242 | before home 41% top 23% bot 19% num 18% | after home 47% top 23% bot 22% num  8%
fantaisie-impromptu  pages ->pages  play 2997->2999/3014 | before home 30% top 30% bot 21% num 19% | after home 38% top 25% bot 25% num 12%
mozart-k545          pages ->pages  play 1275->1271/1288 | before home 28% top 27% bot 20% num 25% | after home 38% top 22% bot 26% num 13%
traumerei            pages ->pages  play  301-> 307/ 339 | before home 33% top 23% bot 25% num 19% | after home 45% top 31% bot 20% num  4%
entertainer          pages ->pages  play 2412->2452/2621 | before home 37% top 23% bot 19% num 21% | after home 41% top 22% bot 23% num 14%
maple-leaf-rag       pages ->pages  play 2123->2174/2566 | before home 23% top 22% bot 20% num 34% | after home 30% top 36% bot 21% num 13%
easy-winners         pages ->pages  play 2388->2293/2524 | before home 28% top 34% bot 23% num 15% | after home 39% top 28% bot 25% num  8%
solace               pages ->pages  play 1978->2086/2164 | before home 31% top 24% bot 20% num 25% | after home 37% top 22% bot 26% num 14%
=== game default (auto) L3
fur-elise            pages ->pages  play  471-> 471/ 905 | before home 54% top 46% bot  0% num  0% | after home 57% top 43% bot  0% num  0%
pathetique-2         pages ->pages  play  350-> 352/1629 | before home 66% top 34% bot  0% num  0% | after home 64% top 36% bot  0% num  0%
clair-de-lune        pages ->pages  play  351-> 350/1468 | before home 64% top 36% bot  0% num  0% | after home 66% top 34% bot  0% num  0%
gymnopedie-1         pages ->pages  play  110-> 110/ 282 | before home 58% top 42% bot  0% num  0% | after home 90% top 10% bot  0% num  0%
prelude-in-c         pages ->pages  play  424-> 424/ 549 | before home 76% top 24% bot  0% num  0% | after home 82% top 18% bot  0% num  0%
chopin-nocturne-eb   pages ->pages  play  428-> 428/1242 | before home 39% top 61% bot  0% num  0% | after home 77% top 23% bot  0% num  0%
fantaisie-impromptu  pages ->pages  play 1614->1614/3014 | before home 74% top 26% bot  0% num  0% | after home 55% top 45% bot  0% num  0%
mozart-k545          pages ->pages  play  723-> 723/1288 | before home 63% top 37% bot  0% num  0% | after home 67% top 33% bot  0% num  0%
traumerei            slices->slices play  123-> 123/ 339 | before home 50% top 50% bot  0% num  0% | after home 69% top 31% bot  0% num  0%
entertainer          pages ->pages  play  781-> 781/2621 | before home 75% top 25% bot  0% num  0% | after home 78% top 22% bot  0% num  0%
maple-leaf-rag       pages ->pages  play  796-> 796/2566 | before home 69% top 31% bot  0% num  0% | after home 88% top 12% bot  0% num  0%
easy-winners         pages ->pages  play  833-> 833/2524 | before home 79% top 21% bot  0% num  0% | after home 70% top 30% bot  0% num  0%
solace               pages ->pages  play  727-> 727/2164 | before home 65% top 35% bot  0% num  0% | after home 68% top 32% bot  0% num  0%
=== game default (auto) L5
fur-elise            slices->slices play  902-> 902/ 905 | before home 43% top 31% bot 26% num  0% | after home 25% top 45% bot 30% num  0%
pathetique-2         slices->slices play 1507->1514/1629 | before home 40% top 31% bot 30% num  0% | after home 33% top 41% bot 25% num  0%
clair-de-lune        slices->slices play 1358->1358/1468 | before home 38% top 36% bot 26% num  0% | after home 39% top 34% bot 28% num  0%
gymnopedie-1         slices->slices play  274-> 274/ 282 | before home 40% top 36% bot 24% num  0% | after home 37% top 32% bot 31% num  0%
prelude-in-c         pages ->pages  play  548-> 548/ 549 | before home 41% top 29% bot 30% num  0% | after home 66% top 24% bot  9% num  0%
chopin-nocturne-eb   slices->slices play 1226->1224/1242 | before home 38% top 33% bot 29% num  0% | after home 40% top 25% bot 35% num  0%
fantaisie-impromptu  pages ->pages  play 2989->2994/3014 | before home 46% top 33% bot 21% num  0% | after home 49% top 32% bot 19% num  0%
mozart-k545          pages ->pages  play 1264->1267/1288 | before home 43% top 29% bot 28% num  0% | after home 45% top 22% bot 33% num  0%
traumerei            pages ->slices play  309-> 325/ 339 | before home 34% top 32% bot 34% num  0% | after home 32% top 28% bot 39% num  0%
entertainer          slices->slices play 2330->2330/2621 | before home 36% top 30% bot 34% num  0% | after home 42% top 26% bot 32% num  0%
maple-leaf-rag       slices->slices play 2252->2252/2566 | before home 30% top 27% bot 43% num  0% | after home 40% top 25% bot 35% num  0%
easy-winners         slices->slices play 2415->2400/2524 | before home 35% top 35% bot 30% num  0% | after home 32% top 40% bot 27% num  0%
solace               slices->slices play 2053->2053/2164 | before home 30% top 34% bot 37% num  0% | after home 37% top 38% bot 25% num  0%
=== game default (auto) L6
fur-elise            slices->slices play  905-> 905/ 905 | before home 32% top 21% bot 21% num 27% | after home 37% top 21% bot 12% num 30%
pathetique-2         slices->slices play 1613->1618/1629 | before home 21% top 20% bot 30% num 29% | after home 25% top 32% bot 24% num 18%
clair-de-lune        slices->slices play 1424->1422/1468 | before home 23% top 28% bot 22% num 27% | after home 17% top 29% bot 27% num 26%
gymnopedie-1         slices->slices play  281-> 281/ 282 | before home 28% top 26% bot 19% num 27% | after home 48% top 26% bot 21% num  6%
prelude-in-c         slices->slices play  549-> 549/ 549 | before home 20% top 23% bot 24% num 33% | after home 48% top 21% bot 29% num  2%
chopin-nocturne-eb   pages ->pages  play 1128->1231/1242 | before home 41% top 23% bot 19% num 18% | after home 47% top 23% bot 22% num  8%
fantaisie-impromptu  slices->slices play 3014->3014/3014 | before home 21% top 19% bot 34% num 26% | after home 23% top 30% bot 28% num 18%
mozart-k545          slices->slices play 1288->1288/1288 | before home 29% top 22% bot 27% num 22% | after home 27% top 27% bot 21% num 25%
traumerei            slices->slices play  339-> 339/ 339 | before home 34% top 25% bot 20% num 21% | after home 37% top 17% bot 34% num 12%
entertainer          slices->slices play 2588->2581/2621 | before home 20% top 25% bot 24% num 30% | after home 26% top 25% bot 27% num 22%
maple-leaf-rag       slices->slices play 2525->2529/2566 | before home 30% top 20% bot 21% num 29% | after home 28% top 37% bot 17% num 18%
easy-winners         pages ->slices play 2388->2508/2524 | before home 28% top 34% bot 23% num 15% | after home 20% top 22% bot 28% num 30%
solace               slices->slices play 2123->2123/2164 | before home 28% top 26% bot 21% num 25% | after home 33% top 20% bot 20% num 27%
=== game default (auto) L7
fur-elise            slices->slices play  905-> 905/ 905 | before home 32% top 21% bot 21% num 27% | after home 37% top 21% bot 12% num 30%
pathetique-2         slices->slices play 1613->1618/1629 | before home 21% top 20% bot 30% num 29% | after home 25% top 32% bot 24% num 18%
clair-de-lune        slices->slices play 1424->1422/1468 | before home 23% top 28% bot 22% num 27% | after home 17% top 29% bot 27% num 26%
gymnopedie-1         slices->slices play  281-> 281/ 282 | before home 28% top 26% bot 19% num 27% | after home 48% top 26% bot 21% num  6%
prelude-in-c         slices->slices play  549-> 549/ 549 | before home 20% top 23% bot 24% num 33% | after home 48% top 21% bot 29% num  2%
chopin-nocturne-eb   pages ->pages  play 1128->1231/1242 | before home 41% top 23% bot 19% num 18% | after home 47% top 23% bot 22% num  8%
fantaisie-impromptu  slices->slices play 3014->3014/3014 | before home 21% top 19% bot 34% num 26% | after home 23% top 30% bot 28% num 18%
mozart-k545          slices->slices play 1288->1288/1288 | before home 29% top 22% bot 27% num 22% | after home 27% top 27% bot 21% num 25%
traumerei            slices->slices play  339-> 339/ 339 | before home 34% top 25% bot 20% num 21% | after home 37% top 17% bot 34% num 12%
entertainer          slices->slices play 2588->2581/2621 | before home 20% top 25% bot 24% num 30% | after home 26% top 25% bot 27% num 22%
maple-leaf-rag       slices->slices play 2525->2529/2566 | before home 30% top 20% bot 21% num 29% | after home 28% top 37% bot 17% num 18%
easy-winners         pages ->slices play 2388->2508/2524 | before home 28% top 34% bot 23% num 15% | after home 20% top 22% bot 28% num 30%
solace               slices->slices play 2123->2123/2164 | before home 28% top 26% bot 21% num 25% | after home 33% top 20% bot 20% num 27%
```

## Known limit
At L6/L7, when the auto-chooser picks the whole-song **slice** layout (no note maps), a hand with ~20 distinct pitches fills nearly every key. Home-row share there only moves a little. The large gains are on note maps (the per-passage maps the videos show). Making slices passage-based, or favouring note maps at L6/L7, is a possible follow-up.

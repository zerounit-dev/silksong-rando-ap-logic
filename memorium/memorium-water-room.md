# Memorium Water Room (Arborium_05)

**Game ID:** Arborium_05

**Contributors:** heric, Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Center | ✓ |
| S2 | right side | ✓ |
| S3 | Fishing Spot 1 | ✓ |
| S4 | Fishing Spot 2 | ✓ |
| S5 | Fishing Spot 3 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T | top1 | Center | [Memorium Karak (Arborium_06)](memorium-karak.md) | B | prereq water karak ceiling AND ( Faydown cloak OR silk soar OR (elite ball knowledge AND dash either AND hard beast heal stall AND hard delvers drill stall)) |  | Verified | ✓ |  |
| R | right1 | right side | [Memorium Seed Shooty (Arborium_03)](memorium-seed-shooty.md) | T | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| sw | swim | right side | Center | swim OR (proficient movement AND (dash left AND medium beast pogo AND hard damage boost off pond skipper AND hard air bind stall AND medium pogo off pond skipper)) OR (clawline left x 2 AND (faydown OR ledge grab left) AND (drifters OR easy [parry,flea brew,flintslate] stall)) OR (clawline left x 2 AND faydown AND proficient movement) |  | Verified | ✓ |  |
| sw | swim | Center | right side | swim AND (ledge grab either OR cling grip either OR easy pogo off pond skipper OR faydown) |  | Verified | ✓ |  |
| F1 | fishing 1 | right side | Fishing Spot 3 | None |  | Verified |  |  |
| F2 | fishing 2 | Center | Fishing Spot 3 | None |  | Verified |  |  |
| F3 | Fishing 3 | Center | Fishing Spot 2 | None |  | Verified |  |  |
| F4 | Fishing 4 | Center | Fishing Spot 1 | Invalid |  | Verified |  | Cant reach |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Memorium - Memory Locket | Center | (faydown cloak AND (swim OR cling grip right) AND easy pogo off Gahlia AND (easy pogo off  pollenica OR sharpdart OR dash left)) OR (faydown AND (easy beast pogo OR clawline left x 3) AND (swim OR cling grip right OR easy pogo off pollenica)) |  | Verified | collectible | ✓ | (faydown cloak AND (clawline left OR medium beast pogo OR (dash AND (swim OR easy pogo off Gahlia AND (easy pogo off  pollenica OR clawline left OR sharpdart)))) OR |
| 2 | Water karak ceiling | Center | ( ( silksoar OR faydown cloak ) AND break wall up ) |  | Verified | blockade |  | one way thingy |
| 3 | Shellwood Gnat Flying Armored 1 | right side | None |  | Verified | enemy | ✓ |  |
| 4 | Gahlia 1 | Center | (faydown cloak AND (swim OR cling grip right) AND easy pogo off Gahlia AND (easy pogo off  pollenica OR sharpdart OR dash left)) OR (faydown AND (easy beast pogo OR clawline left x 3) AND (swim OR cling grip right OR easy pogo off pollenica)) |  | Verified | enemy | ✓ |  |
| 5 | Gahlia 2 | Center | Easy pogo off gahlia OR Faydown Cloak OR ( Silk soar AND ( Clawline left OR sharpdart ) ) OR easy pale nails use x 1 |  | Verified | enemy | ✓ |  |
| 6 | Gahlia 3 | Center | None |  | Verified | enemy | ✓ |  |
| 7 | Pollenica 1 | Center | (faydown cloak AND (swim OR cling grip right) AND easy pogo off Gahlia AND (easy pogo off  pollenica OR sharpdart OR dash left)) OR (faydown AND (easy beast pogo OR clawline left x 3) AND (swim OR cling grip right OR easy pogo off pollenica)) |  | Verified | enemy | ✓ |  |
| 8 | Shellwood Gnat Walking Armored 1 | right side | None |  | Verified | enemy | ✓ |  |
| 9 | Pond Skipper 1 | right side | None |  | Verified | enemy | ✓ |  |
| 10 | Pond Skipper 2 | right side | None |  | Verified | enemy | ✓ |  |
| 11 | Fishing Spot 1 — Memorium Shellwood | Fishing Spot 1 | ( go fishing OR go plasmium fishing ) AND invalid |  | Verified | reelbugs | ✓ | Cant reach, no floor |
| 12 | Fishing Spot 2 — Memorium Shellwood | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 13 | Fishing Spot 3 — Memorium Shellwood | Fishing Spot 3 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

All the shellwood gnats in this scene are either tied to the walking/flying armored variants, which share a journal definition, or are attached to a pondskipper that has it disabled in the FSM.

## Room Images

### Connections

[![Connections for Memorium Water Room (Arborium_05)](../00-annotations/memorium/memorium-water-room-connections.png)](../00-annotations/memorium/memorium-water-room-connections.png)

### Checks

[![Checks for Memorium Water Room (Arborium_05)](../00-annotations/memorium/memorium-water-room-checks.png)](../00-annotations/memorium/memorium-water-room-checks.png)

### Scene

[![Scene for Memorium Water Room (Arborium_05)](../00-annotations/memorium/memorium-water-room-scene.png)](../00-annotations/memorium/memorium-water-room-scene.png)

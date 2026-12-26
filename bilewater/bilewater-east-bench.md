# Bilewater East Bench (Shadow_08)

**Game ID:** Shadow_08

**Contributors:** Herchey, Hutyrix, and Sadako Yamamura

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | top right | ✓ |
| S2 | right room | ✓ |
| S3 | bench room | ✓ |
| S4 | bench entrance | ✓ |
| S5 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C | ceiling | top right | [Bilewater Lower Trap Gauntlet Hall (Shadow_10)](bilewater-lower-trap-gauntlet-hall.md) | LR | none |  | Verified | ✓ |  |
| L | left | bench entrance | [Bilewater Mothleaf Hall (Shadow_27)](bilewater-mothleaf-hall.md) | R | none |  | Verified | ✓ | Noted as unsafe, 02/12  Pitch black, requires EBK to traverse through. It will be logical someday, but it requires good breakable wall syntax |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RB | right to bench | right room | bench room | break wall left AND  (cling grip either OR scuttlebrace) |  | Verified | ✓ | breakable wall |
| RB | right to bench | bench room | right room | break wall right AND  (proficient movement (pogo on corpse sacks) OR cling grip right OR silk soar OR scuttlebrace OR  (cling grip left AND    (clawline right OR    (ledge grab right AND (sharpdart OR drifter's)) OR   (faydown AND (drifter's OR dash right OR sharpdart)) OR   (drifter's AND (dash right OR sharpdart)) ))) |  | Verified | ✓ | breakable wall |
| BE | bench entrance to bench room | bench entrance | bench room | break wall right |  | Verified | ✓ | breakable wall |
| BE | bench entrance to bench room | bench room | bench entrance | break wall left |  | Verified | ✓ | breakable wall |
| TR | top right to right | top right | right room | swim OR dash left OR clawline left OR sharpdart OR drifter's OR faydown OR easy beast pogo |  | Verified | ✓ |  |
| TR | top right to right | right room | top right | cling grip both AND (clawline right OR sharpdart OR run OR (drifter's cloak AND (proficient movement OR faydown cloak))) AND (faydown cloak OR (hard scuttlebrace AND elite ball knowledge)) |  | Verified | ✓ | Weird, inconsistent glitch that lets Hornet fly to the top of the room by scuttling against the left wall. |
| NP | not possible | right room | Fishing Spot 1 | invalid |  | Verified | ✓ | I do not believe it is possible to fish this pond. - hero, 12/25 |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Bilewater - Storeroom Record | bench room | none |  | Verified | lore | ✓ |  |
| 2 | Bilewater East Bench | bench room | none |  | Verified | bench | ✓ |  |
| 3 | Bilewater East Bench Left Exit Wall | bench entrance | break wall left |  | Verified | blockade |  |  |
| 4 | muckmaggot 1 | top right | Combat requirements |  | Verified | enemy |  |  |
| 5 | muckmaggot 2 | right room | Combat requirements |  | Verified | enemy |  |  |
| 6 | Fishing Spot 1 — Swamp Bilewater Pens Outer | Fishing Spot 1 | ( go fishing OR go plasmium fishing ) AND invalid |  | Verified | reelbugs | ✓ | pretty sure this isn't actually fishable from anywhere - hero, 12/25 |

## Room Images

### Connections

[![Connections for Bilewater East Bench (Shadow_08)](../00-annotations/bilewater/bilewater-east-bench-connections.png)](../00-annotations/bilewater/bilewater-east-bench-connections.png)

### Checks

[![Checks for Bilewater East Bench (Shadow_08)](../00-annotations/bilewater/bilewater-east-bench-checks.png)](../00-annotations/bilewater/bilewater-east-bench-checks.png)

### Scene

[![Scene for Bilewater East Bench (Shadow_08)](../00-annotations/bilewater/bilewater-east-bench-scene.png)](../00-annotations/bilewater/bilewater-east-bench-scene.png)

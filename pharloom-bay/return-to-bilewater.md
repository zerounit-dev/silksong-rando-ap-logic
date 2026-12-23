# Return to Bilewater (Bay_04)

**Game ID:** Bay_04

**Contributors:** Pilky

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | left | ✓ |
| S2 | right | ✓ |
| S3 | center | ✓ |
| S4 | lake platform | ✓ |
| S5 | Fishing Spot 1 | ✓ |
| S6 | Fishing Spot 2 | ✓ |
| S7 | Fishing Spot 3 | ✓ |
| S8 | Fishing Spot 4 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | left | [Bilewater Shakra Room (Shadow_23)](../bilewater/bilewater-shakra-room.md) | R | prereq Pharloom Bay Return to Bilewater Wall |  | Verified | ✓ |  |
| R | right1 | right | [Pharloom Bay Side Room (Bay_03)](pharloom-bay-side-room.md) | L | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LC | left to center | left | center | sprint right OR dash right OR clawline right OR sharpdart OR faydown OR drifters OR medium shaman pogo OR easy beast pogo OR easy [beast,architect,wanderer,seafarer] charge OR (proficient movement AND cling grip left) OR easy [plasmium,voltvessels] stall OR medium [flintslate] stall x 2 OR flea brew OR ((ledge grab right OR cling grip right) AND (easy [flintslate,rune rage,parry,thread storm,pale nails] stall OR easy shaman pogo OR medium hunter pogo OR hard silkspear stall)) OR hard seafarer pogo OR (medium damage boost off miremite AND (ledge grab right OR cling grip right)) |  | Verified | ✓ |  |
| LC | left to center | center | left | none |  | Verified | ✓ |  |
| RP | right to platform | right | lake platform | swim OR sprint left OR dash left OR clawline left OR sharpdart OR faydown OR drifters OR flea brew OR easy [hunter,architect,beast] pogo OR medium shaman pogo OR easy [beast,architect,seafarer] charge OR medium wanderer charge OR easy voltvessels stall OR easy enemy pogo off [kuttler,squib] |  | Verified | ✓ |  |
| RP | right to platform | lake platform | right | swim OR run right OR dash right OR clawline right OR faydown OR drifters OR sharpdart OR (cling grip left AND proficient movement) OR flea brew OR easy [voltvessels,plasmium,flintslate,rune rage,parry,thread storm,pale nails] stall OR easy [hunter,architect,beast,shaman] pogo OR medium seafarer pogo OR (hard silkspear stall AND ledge grab right) |  | Verified | ✓ |  |
| PC | platform to center | lake platform | center | clawline left OR (run left AND dash left)  OR (swim AND (ledge grab left OR faydown OR cling grip left OR easy enemy pogo off [kuttler,squib]))  OR (faydown AND (easy enemy pogo off [kuttler,squib] OR run left OR dash left OR drifters OR medium voltvessels stall x 3 OR medium plasmium stall x 4 OR flea brew OR easy beast pogo OR easy [beast] charge  OR (medium [architect,seafarer] charge AND (ledge grab left OR cling grip left)) OR (proficient movement AND architect slash left AND easy architect pogo)))  OR (drifters AND (run left OR medium [beast,shaman] pogo OR easy [beast,architect,seafarer] charge OR easy [flintslate,voltvessels,plasmium,parry,rune rage,thread storm,pale nails] stall OR easy bind stall OR cling grip left OR (proficient movement AND cling grip right AND ledge grab left)))  OR easy [hunter,wanderer,seafarer] voltwater pogo  OR (sharpdart AND (medium [voltvessels,plasmium] stall OR flea brew OR cling grip left OR ledge grab left OR dash left OR run left OR (proficient movement AND cling grip right)))  OR easy scuttleglide |  | Verified | ✓ |  |
| PC | platform to center | center | lake platform | swim OR clawline right OR sharpdart OR drifters OR (run right AND dash right)  OR (faydown AND (dash right OR run right OR flea brew OR easy voltvessels stall x 2 OR easy [hunter,beast,architect] pogo OR medium shaman pogo OR easy [beast,architect,seafarer] charge))   OR easy [hunter,wanderer] voltwater pogo OR medium seafarer voltwater pogo  OR easy scuttleglide  OR ((run right OR dash right) AND (medium [hunter] pogo AND medium [voltvessels,silkshot original,plasmium] stall))  OR (run right AND easy architect pogo)  OR (medium architect pogo AND (medium voltvessels stall OR medium plasmium stall x 2)) |  | Verified | ✓ |  |
| F1 | Fishing 1 | right | Fishing Spot 4 | None |  | Verified |  |  |
| F2 | Fishing 2 | right | Fishing Spot 2 | None |  | Verified |  |  |
| F3 | Fishing 3 | lake platform | Fishing Spot 2 | None |  | Verified |  |  |
| F4 | Fishing 4 | center | Fishing Spot 2 | None |  | Verified |  |  |
| F5 | Fishing 5 | center | Fishing Spot 1 | None |  | Verified |  |  |
| F6 | Fishing 6 | left | Fishing Spot 1 | None |  | Verified |  |  |
| F7 | Fishing 7 | left | Fishing Spot 3 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Pharloom Bay Return to Bilewater Wall | left | break wall left |  | Verified | blockade | ✓ |  |
| 2 | Squib 1 | right | none |  | Verified | enemy | ✓ |  |
| 3 | Kuttler 1 | right | none |  | Verified | enemy | ✓ |  |
| 4 | Squib 3 | lake platform | none |  | Verified | enemy | ✓ |  |
| 5 | Miremite 1 | left | none |  | Verified | enemy | ✓ |  |
| 6 | Miremite 2 | left | None |  | Verified | enemy | ✓ |  |
| 7 | Saltspore 1 | right | None |  | Verified | enemy | ✓ |  |
| 8 | Saltspore 2 | right | None |  | Verified | enemy | ✓ |  |
| 9 | Saltspore 3 | lake platform | None |  | Verified | enemy | ✓ |  |
| 10 | Saltspore 4 | lake platform | None |  | Verified | enemy | ✓ |  |
| 11 | Saltspore 5 | right | None |  | Verified | enemy | ✓ |  |
| 12 | Saltspore 6 | right | None |  | Verified | enemy | ✓ |  |
| 13 | Saltspore 7 | right | None |  | Verified | enemy | ✓ |  |
| 14 | Saltspore 8 | center | None |  | Verified | enemy | ✓ |  |
| 15 | muckmaggot 2 | left | Combat requirements |  | Verified | enemy |  |  |
| 16 | Fishing Spot 1 — Swamp Bilewater Low | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 17 | Fishing Spot 2 — Bay Left | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 18 | Fishing Spot 3 — Swamp Bilewater Low | Fishing Spot 3 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 19 | Fishing Spot 4 — Bay Left | Fishing Spot 4 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Return to Bilewater (Bay_04)](../00-annotations/pharloom-bay/return-to-bilewater-connections.png)](../00-annotations/pharloom-bay/return-to-bilewater-connections.png)

### Checks

[![Checks for Return to Bilewater (Bay_04)](../00-annotations/pharloom-bay/return-to-bilewater-checks.png)](../00-annotations/pharloom-bay/return-to-bilewater-checks.png)

### Scene

[![Scene for Return to Bilewater (Bay_04)](../00-annotations/pharloom-bay/return-to-bilewater-scene.png)](../00-annotations/pharloom-bay/return-to-bilewater-scene.png)

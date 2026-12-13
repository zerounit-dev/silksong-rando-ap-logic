# Bay_04 (Bay_04)

**Game ID:** Bay_04

**Contributors:** Pilky

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | left | ✓ |
| S2 | right | ✓ |
| S3 | center | ✓ |
| S4 | lake platform | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | left | [Bilewater Shakra Room (Shadow_23)](../bilewater/bilewater-shakra-room.md) | R | prereq shakra plank |  |  | ✓ |  |
| R | right1 | right | [Bay_03 (Bay_03)](bay-03.md) | L | none |  |  | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LC | left to center | left | center | sprint right OR dash right OR clawline right OR sharpdart OR faydown OR drifters OR medium shaman pogo OR easy beast pogo OR easy [beast,architect,wanderer,seafarer] charge OR (proficient movement AND cling grip left) OR easy [plasmium,voltvessels] stall OR medium [flintslate] stall x 2 OR flea brew OR ((ledge grab right OR cling grip right) AND (easy [flintslate,rune rage,parry,thread storm,pale nails] stall OR easy shaman pogo OR medium hunter pogo OR hard silkspear stall)) OR hard seafarer pogo |  |  | ✓ |  |
| LC | left to center | center | left | none |  |  | ✓ |  |
| RP | right to platform | right | lake platform | swim OR sprint left OR dash left OR clawline left OR sharpdart OR faydown OR drifters OR flea brew OR easy [hunter,architect,beast] pogo OR medium shaman pogo OR easy [beast,architect,seafarer] charge OR medium wanderer charge OR easy voltvessels stall |  |  | ✓ |  |
| RP | right to platform | lake platform | right | swim OR run right OR dash right OR clawline right OR faydown OR drifters OR sharpdart OR (cling grip left AND proficient movement) OR flea brew OR easy [voltvessels,plasmium,flintslate,rune rage,parry,thread storm,pale nails] stall OR easy [hunter,architect,beast,shaman] pogo OR medium seafarer pogo |  |  | ✓ |  |
| PC | platform to center | lake platform | center |  |  |  | ✓ |  |
| PC | platform to center | center | lake platform | swim OR clawline right  OR easy [hunter,wanderer] voltwater pogo OR medium seafarer voltwater pogo |  |  | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | shakra plank | left | break wall left |  |  | blockade |  |  |
| 2 | Squib 1 |  |  |  |  | enemy | ✓ |  |
| 3 | Kuttler 1 |  |  |  |  | enemy | ✓ |  |
| 4 | Squib 2 |  |  |  |  | enemy | ✓ |  |
| 5 | Squib 3 |  |  |  |  | enemy | ✓ |  |
| 6 | Miremite 1 |  |  |  |  | enemy | ✓ |  |
| 7 | Miremite 2 |  |  |  |  | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Bay_04 (Bay_04)](../00-annotations/pharloom-bay/bay-04-connections.png)](../00-annotations/pharloom-bay/bay-04-connections.png)

### Checks

[![Checks for Bay_04 (Bay_04)](../00-annotations/pharloom-bay/bay-04-checks.png)](../00-annotations/pharloom-bay/bay-04-checks.png)

### Scene

[![Scene for Bay_04 (Bay_04)](../00-annotations/pharloom-bay/bay-04-scene.png)](../00-annotations/pharloom-bay/bay-04-scene.png)

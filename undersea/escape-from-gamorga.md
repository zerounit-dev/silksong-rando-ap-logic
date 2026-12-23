# Escape from Gamorga (Bay_Island_Basement_03)

**Game ID:** Bay_Island_Basement_03

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Start | ✓ |
| S2 | Nice swim | ✓ |
| S3 | Cave in | ✓ |
| S4 | Cool aid room | ✓ |
| S5 | Top Of cave in | ✓ |
| S6 | Other side of Cave in | ✓ |
| S7 | Submarine | ✓ |
| S8 | Fishing Spot 1 | ✓ |
| S9 | Fishing Spot 2 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUB | bot_sub | Submarine | [Seaswimmer Menu (Bay_Submersible)](../fast-travel/seaswimmer-menu.md) | GB | Prereq Submarine Switch |  | Verified | ✓ |  |
| R | right2 | Start | [Gamorga Basement (Bay_Island_Basement)](gamorga-basement.md) | L | Invalid |  | Verified | ✓ | One way, no turning back now |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NS | Nice swim | Start | Nice swim | Swim |  | Verified | ✓ | Leaveing as one way as going back is just a dead end |
| CI | Cave in | Nice swim | Cave in | ledge grab both OR Cling grip left OR cling grip right OR Faydown cloak OR silk soar OR ( easy [ hunter,wanderer,seafarer] voltvessels water pogo AND easy voltvessels stall ) OR easy shaman pogo |  | Verified | ✓ |  |
| AS1 | Ascent 1 | Cave in | Cool aid room | ( cling grip left AND medium shaman pogo ) OR ( Cling grip left AND spike pogo AND cling grip right ) OR ( faydown cloak AND Spike pogo AND ( ledge grab left OR cling grip left ) ) OR ( Scuttlebrace AND spike pogo ) |  | Verified | ✓ |  |
| AS2 | Ascent 2 | Cave in | Top Of cave in | ( cling grip left AND medium shaman pogo ) OR ( Cling grip left AND spike pogo AND cling grip right ) OR ( faydown cloak AND Spike pogo AND ( ledge grab left OR cling grip left ) ) OR ( Scuttlebrace AND spike pogo ) |  | Verified | ✓ |  |
| TAG | Tiny ass gap | Top Of cave in | Cool aid room | None |  | Verified | ✓ | tight jump but not too bad |
| TAG | Tiny ass gap | Cool aid room | Top Of cave in | ledge grab left OR cling grip left OR faydown cloak OR drifters cloak OR dash left OR sprint left OR clawline left OR sharpdart OR easy flea brew stall OR easy plasmium stall OR easy flintslate stall OR easy voltvessels stall OR easy delvers drill stall OR easy hunter pogo OR easy reaper charge OR easy beast pogo OR easy wanderer charge OR easy architect pogo OR easy shaman pogo OR easy seafarer pogo OR easy air bind stalL OR easy rune rage stalL OR easy thread storm stall OR easy cross stitch stall OR easy pale nails stall |  | Verified | ✓ |  |
| CA2 | Cave in side 2 | Top Of cave in | Other side of Cave in | Spike pogo OR medium naked pogo |  | Verified | ✓ |  |
| SUB | Submarines are cool | Other side of Cave in | Submarine | swim OR sprint left OR dash left OR Clawline left OR sharpdart OR drifters cloak OR faydown cloak OR easy beast pogo |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | seaswimmer fast travel | Submarine | prereq submarine switch |  | Verified | event | ✓ |  |
| 2 | Lifeblood cocoon | Cool aid room | None |  | Verified | resource | ✓ | Yummy cool-aid juice |
| 3 | Submarine Switch | Submarine | none |  | Verified | switch |  |  |
| 4 | Fishing Spot 1 — Bay Blue Island Basement | Fishing Spot 1 | ( go fishing OR go plasmium fishing ) AND Invalid | TODO | Verified | reelbugs | ✓ | lose access to this too |
| 5 | Fishing Spot 2 — Bay Blue Island Basement | Fishing Spot 2 | ( go fishing OR go plasmium fishing ) AND Invalid | TODO | Verified | reelbugs | ✓ | lose access to this too |

## Room Images

### Connections

[![Connections for Escape from Gamorga (Bay_Island_Basement_03)](../00-annotations/undersea/escape-from-gamorga-connections.png)](../00-annotations/undersea/escape-from-gamorga-connections.png)

### Checks

[![Checks for Escape from Gamorga (Bay_Island_Basement_03)](../00-annotations/undersea/escape-from-gamorga-checks.png)](../00-annotations/undersea/escape-from-gamorga-checks.png)

### Scene

[![Scene for Escape from Gamorga (Bay_Island_Basement_03)](../00-annotations/undersea/escape-from-gamorga-scene.png)](../00-annotations/undersea/escape-from-gamorga-scene.png)

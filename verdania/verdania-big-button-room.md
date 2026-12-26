# Verdania Big Button Room (Clover_18)

**Game ID:** Clover_18

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Entrance | ✓ |
| S2 | Shrine | ✓ |
| S3 | Button LR | ✓ |
| S4 | Button UR | ✓ |
| S5 | Button L | ✓ |
| S6 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | Entrance | [Verdania Right Side Tall Room (Clover_03)](verdania-right-side-tall-room.md) | R | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LL | Left Lake | Entrance | Shrine | ( Clawline Right AND ( Faydown Cloak OR Silk Soar ) ) OR ( Swim AND SIlk Soar AND Drifters Cloak ) |  | Verified | ✓ |  |
| LL | Left Lake | Shrine | Entrance | Silk Soar AND Clawline left |  | Verified | ✓ |  |
| RL | Right Lake | Shrine | Button LR | Swim OR ( Clawline Right AND ( easy Shaman crest pogo OR Drifters Cloak OR EAsy pogo off pendragor OR Faydown Cloak ) ) |  | Verified | ✓ |  |
| RL | Right Lake | Button LR | Shrine | Swim OR ( Clawline left AND ( Easy shaman Crest pogo OR Drifters Cloak OR Easy pogo off pendragor OR Faydown Cloak ) ) OR ( Cling Grip Right AND Faydown Cloak AND Drifters Cloak ) |  | Verified | ✓ |  |
| QP1 | Quick platforming 1 | Button LR | Button UR | ( Silk Soar OR Cling Grip Right ) AND ( Faydown Cloak AND Clawline Left AND ( Drifters Cloak OR Clawline Right ) ) |  | Verified | ✓ |  |
| QP1 | Quick platforming 1 | Button UR | Button LR | None |  | Verified | ✓ |  |
| QP2 | Quick Platforming 2 | Button LR | Button L | ( Silk Soar OR Cling Grip Right ) AND ( Faydown Cloak AND Clawline Left AND ( Drifters Cloak OR Clawline Right ) ) |  | Verified | ✓ |  |
| QP2 | Quick Platforming 2 | Button L | Button LR | Drifters Cloak OR Clawline Right OR Easy Beast Crest Pogo OR Faydown Cloak OR Sharpdart |  | Verified | ✓ |  |
| GF1 | go fish 1 | Entrance | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Button LR | Button LR | None |  | Verified | switch | ✓ |  |
| 2 | Button UR | Button UR | None |  | Verified | switch | ✓ |  |
| 3 | Button L | Button L | None |  | Verified | switch | ✓ |  |
| 4 | Big Button | Shrine | prereq button lr AND Prereq button ur AND Prereq Button L |  | Verified | switch | ✓ | Tells you to use Needolin but you dont actually need to own it |
| 5 | Verdania Essence 13 | Shrine | prereq big button |  | Verified | collectible | ✓ |  |
| 6 | Verdania Essence 14 | Shrine | prereq big button |  | Verified | collectible | ✓ |  |
| 7 | Verdania Essence 15 | Shrine | prereq big button |  | Verified | collectible | ✓ |  |
| 8 | Verdania Essence 16 | Shrine | prereq big button |  | Verified | collectible | ✓ |  |
| 9 | Verdania Essence 17 | Shrine | prereq big button |  | Verified | collectible | ✓ |  |
| 10 | Pendra 1 | Entrance | Clawline Right OR Swim |  | Verified | enemy | ✓ |  |
| 11 | Pendragor 1 | Button L | None |  | Verified | enemy | ✓ |  |
| 12 | Pendragor 2 | Button LR | None |  | Verified | enemy | ✓ |  |
| 13 | Pendragor 3 | Shrine | None |  | Verified | enemy | ✓ |  |
| 14 | Leaf Glider 1 | Entrance | None |  | Verified | enemy | ✓ |  |
| 15 | Leaf Glider 2 | Button LR | Invalid |  | Verified | enemy | ✓ | Disabled ancestor; no activation found. |
| 16 | Leaf Glider 3 | Button LR | None |  | Verified | enemy | ✓ |  |
| 17 | Leaf Glider 4 | Button LR | None |  | Verified | enemy | ✓ |  |
| 18 | Leaf Glider 5 | Entrance | None |  | Verified | enemy | ✓ |  |
| 19 | Leaf Glider 6 | Button LR | None |  | Verified | enemy | ✓ |  |
| 20 | Fishing Spot 1 — Verdania | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Verdania Big Button Room (Clover_18)](../00-annotations/verdania/verdania-big-button-room-connections.png)](../00-annotations/verdania/verdania-big-button-room-connections.png)

### Checks

[![Checks for Verdania Big Button Room (Clover_18)](../00-annotations/verdania/verdania-big-button-room-checks.png)](../00-annotations/verdania/verdania-big-button-room-checks.png)

### Scene

[![Scene for Verdania Big Button Room (Clover_18)](../00-annotations/verdania/verdania-big-button-room-scene.png)](../00-annotations/verdania/verdania-big-button-room-scene.png)

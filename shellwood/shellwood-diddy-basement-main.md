# Shellwood Diddy Basement Main (Shellwood_25)

**Game ID:** Shellwood_25

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Left Corridor | ✓ |
| S2 | Left Puddles | ✓ |
| S3 | Right Puddles | ✓ |
| S4 | Right Corridor | ✓ |
| S5 | Fishing Spot 1 | ✓ |
| S6 | Fishing Spot 2 | ✓ |
| S7 | Fishing Spot 3 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | Left Corridor | [Greyroots Basement Tall room (Mosstown_03)](greyroots-basement-tall-room.md) | UR | None |  | Verified | ✓ |  |
| D | door1 | Right Corridor | [Witch Chapel (Shellwood_25b)](witch-chapel.md) | L | INVALID |  | Verified | ✓ | Is a one way door from other side |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LW | Left Wall | Left Corridor | Left Puddles | Cling Grip left OR Cling Grip Right OR Silk soar OR Faydown Cloak OR Scuttlebrace |  | Verified | ✓ |  |
| LW | Left Wall | Left Puddles | Left Corridor | None |  | Verified | ✓ |  |
| PU | Puddles | Left Puddles | Right Puddles | Swim OR Clawline right OR Sharpdart OR Drifters Cloak OR Easy pogo off pond skipper |  | Verified | ✓ |  |
| PU | Puddles | Right Puddles | Left Puddles | Swim OR Clawline left OR Sharpdart OR Drifters Cloak OR Easy pogo off pond skipper |  | Verified | ✓ |  |
| RW | Right Wall | Right Puddles | Right Corridor | Cling Grip left OR Silk soar OR Faydown Cloak OR Scuttlebrace |  | Verified | ✓ |  |
| RW | Right Wall | Right Corridor | Right Puddles | None |  | Verified | ✓ |  |
| F1 | Fishing 1 | Left Puddles | Fishing Spot 3 | None |  | Verified |  |  |
| F2 | Fishing 2 | Right Puddles | Fishing Spot 3 | None |  | Verified |  |  |
| F3 | Fishing 3 | Right Corridor | Fishing Spot 2 | None |  | Verified |  |  |
| F4 | Fishing 4 | Right Corridor | Fishing Spot 1 | swim |  | Verified |  | Might need to add another subroom now cause of this |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Rosary String: Shellwood #2 | Left Puddles | Cling Grip left OR Cling Grip Right OR Silk Soar OR ( Faydown Cloak AND Easy Shaman Crest pogo ) OR Scuttlebrace |  | Verified | collectible | ✓ |  |
| 2 | Relic: Weaver effigy (Keelal, Shellwood) | Right Corridor | Cling Grip Right AND Swim AND ( Clawline Right OR Faydown Cloak OR Drifters Cloak OR Sharpdart OR Easy Beast Crest pogo OR Sprint Right OR Dash Right ) |  | Verified | collectible | ✓ |  |
| 3 | Shellwood Gnat Flying Armored 1 | Left Puddles | None |  | Verified | enemy | ✓ |  |
| 4 | Pond Skipper 1 | Left Puddles | None |  | Verified | enemy | ✓ |  |
| 5 | Pond Skipper 2 | Right Puddles | None |  | Verified | enemy | ✓ |  |
| 6 | Pond Skipper 3 | Right Corridor | None |  | Verified | enemy | ✓ |  |
| 7 | Shellwood Gnat Walking Armored 1 | Right Corridor | None |  | Verified | enemy | ✓ |  |
| 8 | Fishing Spot 1 — Shellwood Under | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 9 | Fishing Spot 2 — Shellwood Under | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 10 | Fishing Spot 3 — Shellwood Under | Fishing Spot 3 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

All the shellwood gnats in this scene are either tied to the walking/flying armored variants, which share a journal definition, or are attached to a pondskipper that has it disabled in the FSM.

## Room Images

### Connections

[![Connections for Shellwood Diddy Basement Main (Shellwood_25)](../00-annotations/shellwood/shellwood-diddy-basement-main-connections.png)](../00-annotations/shellwood/shellwood-diddy-basement-main-connections.png)

### Checks

[![Checks for Shellwood Diddy Basement Main (Shellwood_25)](../00-annotations/shellwood/shellwood-diddy-basement-main-checks.png)](../00-annotations/shellwood/shellwood-diddy-basement-main-checks.png)

### Scene

[![Scene for Shellwood Diddy Basement Main (Shellwood_25)](../00-annotations/shellwood/shellwood-diddy-basement-main-scene.png)](../00-annotations/shellwood/shellwood-diddy-basement-main-scene.png)

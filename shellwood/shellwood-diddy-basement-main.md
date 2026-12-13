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
| 8 | Shellwood Gnat 1 | Left Corridor | defeat Shellwood Gnat Flying Armored 1 |  | Verified | enemy | ✓ | Spawns upon death of Flying Armored Gnat.  False positive marked as invalid by the tool. |
| 9 | Shellwood Gnat 2 | Right Corridor | defeat Shellwood Gnat Flying Armored 1 |  | Verified | enemy | ✓ | Spawns upon death of Walking Armored Gnat.  False positive marked as invalid by the tool. |
| 10 | Shellwood Gnat 3 | Left Puddles | Invalid AND defeat Pond Skipper 1 |  | Verified | enemy | ✓ | Designed to spawn upon death of Pond Skipper, but FSM never activates it. |
| 11 | Shellwood Gnat 4 | Right Puddles | Invalid AND defeat Pond Skipper 2 |  | Verified | enemy | ✓ | Designed to spawn upon death of Pond Skipper, but FSM never activates it. |
| 12 | Shellwood Gnat 5 | Right Corridor | Invalid AND defeat Pond Skipper 3 |  | Verified | enemy | ✓ | Designed to spawn upon death of Pond Skipper, but FSM never activates it. |

## Room Images

### Connections

[![Connections for Shellwood Diddy Basement Main (Shellwood_25)](../00-annotations/shellwood/shellwood-diddy-basement-main-connections.png)](../00-annotations/shellwood/shellwood-diddy-basement-main-connections.png)

### Checks

[![Checks for Shellwood Diddy Basement Main (Shellwood_25)](../00-annotations/shellwood/shellwood-diddy-basement-main-checks.png)](../00-annotations/shellwood/shellwood-diddy-basement-main-checks.png)

### Scene

[![Scene for Shellwood Diddy Basement Main (Shellwood_25)](../00-annotations/shellwood/shellwood-diddy-basement-main-scene.png)](../00-annotations/shellwood/shellwood-diddy-basement-main-scene.png)

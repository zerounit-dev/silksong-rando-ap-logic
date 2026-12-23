# Shellwood Sister Splinter Bench (Shellwood_01b)

**Game ID:** Shellwood_01b

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Above Arena | ✓ |
| S2 | Arena | ✓ |
| S3 | Bench Toll | ✓ |
| S4 | Elevator Platform | ✓ |
| S5 | Upper Main | ✓ |
| S6 | Upper Hidden | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UR | right1 | Elevator Platform | [Shellwood Upper Bellhart Entrance (Shellwood_13)](shellwood-upper-bellhart-entrance.md) | LL | None |  | Verified | ✓ |  |
| MR | right3 | Upper Hidden | [Shellwood Hidden Bellhart Connection (Shellwood_15)](shellwood-hidden-bellhart-connection.md) | L | activate Shellwood 15 Wall IN Shellwood Hidden Bellhart Connection |  | Verified | ✓ |  |
| LL | left2 | Bench Toll | [Shellwood Big Room Left (Shellwood_02)](shellwood-big-room-left.md) | UR | None |  | Verified | ✓ |  |
| UL | left1 | Upper Main | [Shellwood Flower Pogo Upper Hall (Shellwood_20)](shellwood-flower-pogo-upper-hall.md) | R | None |  | Verified | ✓ |  |
| LR | right2 | Above Arena | [Shellwood Right Side Big Room (Shellwood_01)](shellwood-right-side-big-room.md) | UL | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AD | Arena Drop | Above Arena | Arena | None |  | Verified | ✓ |  |
| AD | Arena Drop | Arena | Above Arena | Silk Soar |  | Verified | ✓ |  |
| AE | Arena Exit | Arena | Bench Toll | Ledge Grab Right OR Scuttlebrace OR Cling Grip Right OR Cling Grip Left OR Faydown Cloak OR Silk Soar OR easy seafarer pogo |  | Verified | ✓ |  |
| AE | Arena Exit | Bench Toll | Arena | None |  | Verified | ✓ |  |
| CL1 | Climb 1 | Bench Toll | Upper Hidden | ( Cling Grip Right AND CLing Grip Left AND ( Clawline Left OR Dash Left OR Sharpdart OR Drifters Cloak OR Faydown Cloak OR easy Beast Crest pogo ) ) OR Silk Soar |  | Verified | ✓ |  |
| CL1 | Climb 1 | Upper Hidden | Bench Toll | None |  | Verified | ✓ |  |
| EL | Elevator | Bench Toll | Elevator Platform | Activate Shellwood Elevator Button 2 |  | Verified | ✓ |  |
| EL | Elevator | Elevator Platform | Bench Toll | Activate Shellwood Elevator Button 2 |  | Verified | ✓ |  |
| CL2 | Climb 2 | Upper Main | Bench Toll | None |  | Verified | ✓ |  |
| CL2 | Climb 2 | Bench Toll | Upper Main | Silk Soar  OR (cling grip left AND (cling grip right OR ledge grab left  OR faydown  OR easy [voltvessels,plasmium] stall  OR medium flea brew stall OR hard delvers drill stall OR easy beast bind stall OR easy shaman pogo OR easy beast charge OR medium beast pogo )) OR easy scuttlebrace |  | Verified | ✓ | there is a ledge you can't get up with a regular jump and can't walljump |
| HP | Hidden Path | Upper Main | Upper Hidden | None |  | Verified | ✓ |  |
| HP | Hidden Path | Upper Hidden | Upper Main | None |  | Verified | ✓ |  |
| EP | Elevator Platform | Upper Main | Elevator Platform | None |  | Verified | ✓ |  |
| EP | Elevator Platform | Elevator Platform | Upper Main | Ledge Grab Left OR Scuttlebrace OR Cling Grip Left OR Faydown Cloak OR Silk Soar |  | Verified | ✓ |  |
| CL3 | Climb 3 | Above Arena | Bench Toll | Cling Grip Right OR Cling Grip Left OR Silk Soar OR Scuttlebrace |  | Verified | ✓ |  |
| CL3 | Climb 3 | Bench Toll | Above Arena | None |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Rosary String: Shellwood #1 | Upper Hidden | None |  | Verified | collectible | ✓ |  |
| 2 | Sister Splinter Toll Bench | Bench Toll | unlock Bench Rosary Lock |  | Verified | bench | ✓ |  |
| 3 | Craw Summons | Bench Toll | Craw Summons Ready |  | Verified | collectible | ✓ |  |
| 4 | Shellwood Elevator Button 2 | Elevator Platform | None |  | Verified | switch | ✓ |  |
| 5 | Bench Rosary Lock | Bench Toll | Spend 40 Rosaries |  | Verified | lock | ✓ |  |
| 6 | Phacia 1 | Arena | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 7 | Splinter 1 | Arena | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 8 | Splinterhorn 1 | Arena | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 9 | Splinter 2 | Arena | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 10 | Splinter 3 | Arena | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 11 | Splinterhorn 2 | Arena | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 12 | Phacia 2 | Arena | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 13 | Phacia 3 | Arena | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 14 | Phacia 4 | Upper Main | None |  | Verified | enemy | ✓ |  |
| 15 | Gahlia 1 | Upper Main | none |  | Verified | enemy | ✓ |  |
| 16 | Gahlia 2 | Upper Hidden | None |  | Verified | enemy | ✓ |  |
| 17 | Gahlia 3 | Upper Hidden | None |  | Verified | enemy | ✓ |  |
| 18 | Gahlia 4 | Upper Main | None |  | Verified | enemy | ✓ |  |
| 19 | Void Mass 1 | Arena | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 20 | Shellwood Toll Bench Arena | Arena | Combat Requirements |  | Verified | gauntlet | ✓ |  |

## Room Images

### Connections

[![Connections for Shellwood Sister Splinter Bench (Shellwood_01b)](../00-annotations/shellwood/shellwood-sister-splinter-bench-connections.png)](../00-annotations/shellwood/shellwood-sister-splinter-bench-connections.png)

### Checks

[![Checks for Shellwood Sister Splinter Bench (Shellwood_01b)](../00-annotations/shellwood/shellwood-sister-splinter-bench-checks.png)](../00-annotations/shellwood/shellwood-sister-splinter-bench-checks.png)

### Scene

[![Scene for Shellwood Sister Splinter Bench (Shellwood_01b)](../00-annotations/shellwood/shellwood-sister-splinter-bench-scene.png)](../00-annotations/shellwood/shellwood-sister-splinter-bench-scene.png)

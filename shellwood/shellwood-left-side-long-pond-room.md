# Shellwood Left Side Long Pond Room (Shellwood_04b)

**Game ID:** Shellwood_04b

**Contributors:** Pyxl, hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Right Lake | ✓ |
| S2 | Left Lake | ✓ |
| S3 | Top Left | ✓ |
| S4 | Shellgrave Plaform | ✓ |
| S5 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | Right Lake | [Shellwood Lower Left Tall Room (Shellwood_03)](shellwood-lower-left-tall-room.md) | LL | None |  | Verified | ✓ |  |
| RC | top2 | Shellgrave Plaform | [Shellgrave (Shellgrave)](shellgrave.md) | F | None |  | Verified | ✓ |  |
| L | left1 | Left Lake | [Shellwood Lower Toll bench (Shellwood_08c)](shellwood-lower-toll-bench.md) | R | Break Vines Left |  | Verified | ✓ |  |
| LC | top1 | Top Left | [shellwood Far Left Tall Room (Shellwood_04c)](shellwood-far-left-tall-room.md) | F | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PC | Pond Crossing | Left Lake | Right Lake | ((Act 1 OR Act 2 ) AND ( Swim OR Clawline Right OR ( Dash Right AND Drifters Cloak ) OR (Faydown AND Drifters AND easy [hunter,reaper,beast,witch,architect,seafarer] pogo) OR ( Faydown Cloak AND easy pogo off pond skipper) OR ( Drifters Cloak AND (easy Pogo off pond skipper OR easy shaman pogo OR medium [flea brew,plasmium] stall 3)) OR ( Faydown Cloak AND Hard pogo off pondcatcher ) OR (medium [hunter,wanderer] voltwater pogo x 5))) OR ( ACT 3 AND ( ( Swim AND ( Ledge grab Right OR Cling grip Right OR Faydown Cloak OR Easy flea brew stall OR easy plasmium stall OR easy delvers drill stall OR easy voltvessels stall OR Clawline Right OR Easy air bind stall OR easy rune rage stall OR easy thread storm stall OR easy cross stitch stall OR sharpdart OR Easy silkspear stall OR easy shaman pogo OR Easy beast pogo OR Medium hunter pogo (You literally just clip up the ledge when pogoing????) OR medium reaper pogo OR medium pogo off pond skipper OR medium pogo off pondcatcher OR medium naked pogo ) ) OR ( Faydown Cloak AND Drifters Cloak AND Clawline Right AND Medium pogo off pond skipper ) ) ) |  | Verified | ✓ | Voltvessel water pogo crusade was here 17/11  Sprint Right AND Drifters was insufficient! |
| PC | Pond Crossing | Right Lake | Left Lake | ( ( ACT 1 OR ACT 2 ) AND ( Swim OR Clawline left OR ( Faydown Cloak AND easy Pogo off pond skipper ) OR ( Drifters Cloak AND (easy Pogo off pond skipper OR easy shaman pogo OR medium [flea brew,plasmium] stall 3)) OR (Faydown AND Drifters AND easy [hunter,reaper,beast,witch,architect,seafarer] pogo) OR medium [hunter,wanderer] voltwater pogo x 5) ) OR ( ACT 3 AND ( Swim OR ( Faydown Cloak AND Drifters Cloak AND Clawline Left AND Medium pogo off pond skipper ) ) ) |  | Verified | ✓ | Removed ( Sprint left AND ( Drifters Cloak OR ( Dash left AND medium shaman pogo ) ) ). Feels impossible without ledge grabs or additional stalls.  Drifters and shaman pogo is easy though. |
| TL | Top Left | Top Left | Left Lake | None |  | Verified | ✓ |  |
| TL | Top Left | Left Lake | Top Left | Cling grip either OR Scuttlebrace OR Faydown CLoak OR Medium pogo off pondcatcher OR Silk Soar |  | Verified | ✓ |  |
| TR | Top Right | Shellgrave Plaform | Right Lake | None |  | Verified | ✓ |  |
| TR | Top Right | Right Lake | Shellgrave Plaform | silk soar OR  ((ACT 1 OR ACT 2) AND (Ledge grab either OR Cling grip either OR Faydown Cloak OR Medium pogo off pondcatcher OR rosary cannon pogo))   OR (faydown AND (ledge grab either OR cling grip either OR easy [seafarer,shaman] pogo OR easy [air bind,delvers drill,flea brew,voltvessels,plasmium] stall OR medium scuttlebrace)) |  | Verified | ✓ | Added silk soar, and act 1 OR act 2 requirement. Also some faydown ways to reach during act 3. -Hutyrix, Dec 19 2026 |
| F1 | Fishing | Left Lake | Fishing Spot 1 | None |  | Verified |  |  |
| F2 | Fishing2 | Right Lake | Fishing Spot 1 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Garmond and Zaza Act 3 Meeting Shellwood | Left Lake | Act 3 |  | Verified | event | ✓ |  |
| 2 | Pond Skipper 1 | Right Lake | None |  | Verified | enemy | ✓ |  |
| 3 | Pond Skipper 2 | Left Lake | None |  | Verified | enemy | ✓ |  |
| 4 | Pond Skipper 3 | Right Lake | None |  | Verified | enemy | ✓ |  |
| 5 | Pondcatcher 1 | Right Lake | None |  | Verified | enemy | ✓ | FSM Boolean flags: pilgrimFisherPossessed |
| 6 | Pondcatcher 2 | Left Lake | Normal World Spawn |  | Verified | enemy | ✓ | FSM Boolean flags: pilgrimFisherPossessed |
| 7 | Void Mass 1 | Left Lake | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 8 | Pilgrim Hornfly 1 | Left Lake | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 9 | Pondcatcher 3 | Left Lake | Black Thread World Spawn |  | Verified | enemy | ✓ | FSM Boolean flags: pilgrimFisherPossessed |
| 10 | Shellwood Gnat 1 | Right Lake | defeat Pond Skipper 1 |  | Verified | enemy | ✓ | spawned upon skipper death |
| 11 | Shellwood Gnat 2 | Left Lake | defeat Pond Skipper 2 |  | Verified | enemy | ✓ | spawned upon skipper death |
| 12 | Shellwood Gnat 3 | Right Lake | defeat Pond Skipper 3 |  | Verified | enemy | ✓ | spawned upon skipper death |
| 13 | Fishing Spot 1 — Shellwood Low | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

Updated 14/11 - Pyxl
Updated, Act 3 syntax for TR, some changes in PC, Dec 19 2026 - Hutyrix

## Room Images

### Connections

[![Connections for Shellwood Left Side Long Pond Room (Shellwood_04b)](../00-annotations/shellwood/shellwood-left-side-long-pond-room-connections.png)](../00-annotations/shellwood/shellwood-left-side-long-pond-room-connections.png)

### Checks

[![Checks for Shellwood Left Side Long Pond Room (Shellwood_04b)](../00-annotations/shellwood/shellwood-left-side-long-pond-room-checks.png)](../00-annotations/shellwood/shellwood-left-side-long-pond-room-checks.png)

### Scene

[![Scene for Shellwood Left Side Long Pond Room (Shellwood_04b)](../00-annotations/shellwood/shellwood-left-side-long-pond-room-scene.png)](../00-annotations/shellwood/shellwood-left-side-long-pond-room-scene.png)

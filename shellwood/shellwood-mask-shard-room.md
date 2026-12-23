# Shellwood Mask Shard Room (Shellwood_14)

**Game ID:** Shellwood_14

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Fishing Spot 1 | ✓ |
| S2 | Left Entrance | ✓ |
| S3 | Mask Shard | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | Left Entrance | [Shellwood Lower Left Tall Room (Shellwood_03)](shellwood-lower-left-tall-room.md) | MR | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GMS | get mask shard | Left Entrance | Mask Shard | Ledge Grab Right OR Dash Right OR Clawline Right OR Faydown Cloak OR Drifters Cloak OR Easy Beast Crest pogo OR easy hunter pogo OR easy wanderer pogo OR easy reaper pogo OR easy shaman pogo |  | Verified | ✓ |  |
| GF1 | go fishing 1 | Left Entrance | Fishing Spot 1 | none |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Mask Shard: Shellwood | Mask Shard | none |  | Verified | collectible | ✓ |  |
| 2 | Phacia 1 | Mask Shard | prereq Mask Shard: Shellwood |  | Verified | enemy | ✓ | FSM Boolean flags: shellwood14_ambushed |
| 3 | Phacia 2 | Mask Shard | prereq Mask Shard: Shellwood |  | Verified | enemy | ✓ | FSM Boolean flags: shellwood14_ambushed |
| 4 | Phacia 3 | Mask Shard | prereq Mask Shard: Shellwood |  | Verified | enemy | ✓ | FSM Boolean flags: shellwood14_ambushed |
| 5 | Phacia 4 | Mask Shard | prereq Mask Shard: Shellwood |  | Verified | enemy | ✓ | FSM Boolean flags: shellwood14_ambushed |
| 6 | Phacia 5 | Left Entrance | prereq Mask Shard: Shellwood |  | Verified | enemy | ✓ | FSM Boolean flags: shellwood14_ambushed |
| 7 | Fishing Spot 1 — Shellwood High | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

Updated 14/11 - Pyxl

## Room Images

### Connections

[![Connections for Shellwood Mask Shard Room (Shellwood_14)](../00-annotations/shellwood/shellwood-mask-shard-room-connections.png)](../00-annotations/shellwood/shellwood-mask-shard-room-connections.png)

### Checks

[![Checks for Shellwood Mask Shard Room (Shellwood_14)](../00-annotations/shellwood/shellwood-mask-shard-room-checks.png)](../00-annotations/shellwood/shellwood-mask-shard-room-checks.png)

### Scene

[![Scene for Shellwood Mask Shard Room (Shellwood_14)](../00-annotations/shellwood/shellwood-mask-shard-room-scene.png)](../00-annotations/shellwood/shellwood-mask-shard-room-scene.png)

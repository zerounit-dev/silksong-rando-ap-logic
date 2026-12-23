# Crustnut (Coral_41)

**Game ID:** Coral_41

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Start | ✓ |
| S2 | End | ✓ |
| S3 | Shard Platform | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | Start | [Sands of Karak Tall Centre Room (Coral_35b)](sands-of-karak-tall-centre-room.md) | UML | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WR | Whole Room | Start | End | Cling grip Left AND ( ( Clawline Left OR Sharpdart OR ( Dash Left AND ( Drifters Cloak OR easy Beast Crest pogo ) ) ) OR ( easy Beast crest pogo AND Faydown Cloak AND easy Needle Strike stall ) ) |  | Verified | ✓ |  |
| WR | Whole Room | End | Start | Cling grip Either AND ( ( Clawline Right OR Sharpdart OR ( Dash Right AND ( Drifters Cloak OR easy Beast Crest pogo ) ) ) OR ( easy Beast crest pogo AND Faydown Cloak AND easy Needle Strike stall) ) |  | Verified | ✓ |  |
| SD | Shard Detour | Start | Shard Platform | Silk Soar OR ( Scuttlebrace AND ( Clawline Left OR Sharpdart ) ) OR ( Cling grip Right AND ( Dash Right OR Clawline Right OR Sharpdart OR easy Beast Crest pogo OR Faydown Cloak OR Drifters Cloak ) ) |  | Verified | ✓ |  |
| SD | Shard Detour | Shard Platform | Start | None |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Crustnut | End | None |  | Verified | collectible | ✓ |  |
| 2 | Shard Cache: Sands of Karak #11 | Shard Platform | None |  | Verified | resource | ✓ |  |
| 3 | Driznarga 1 | End | None |  | Verified | enemy | ✓ |  |
| 4 | Coral Furm 1 | Start | None |  | Verified | enemy | ✓ |  |
| 5 | Coral Furm 2 | Start | None |  | Verified | enemy | ✓ |  |
| 6 | Coral Furm 3 | End | None |  | Verified | enemy | ✓ |  |
| 7 | Coral Furm 4 | End | None |  | Verified | enemy | ✓ |  |
| 8 | Driznit 1 | Shard Platform | None |  | Verified | enemy | ✓ |  |
| 9 | Sandcarver | Start | Combat requirements |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Crustnut (Coral_41)](../00-annotations/sands-of-karak/crustnut-connections.png)](../00-annotations/sands-of-karak/crustnut-connections.png)

### Checks

[![Checks for Crustnut (Coral_41)](../00-annotations/sands-of-karak/crustnut-checks.png)](../00-annotations/sands-of-karak/crustnut-checks.png)

### Scene

[![Scene for Crustnut (Coral_41)](../00-annotations/sands-of-karak/crustnut-scene.png)](../00-annotations/sands-of-karak/crustnut-scene.png)

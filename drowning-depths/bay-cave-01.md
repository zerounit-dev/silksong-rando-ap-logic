# Bay_Cave_01 (Bay_Cave_01)

**Game ID:** Bay_Cave_01

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | nautilus | ✓ |
| S2 | left side | ✓ |
| S3 | left platform | ✓ |
| S4 | shell cache platform | ✓ |
| S5 | right side | ✓ |
| S6 | snipe cache | ✓ |
| S7 | Fishing Spot 1 | ✓ |
| S8 | Fishing Spot 2 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | right side | [Bay_Cave_09 (Bay_Cave_09)](bay-cave-09.md) | L1 | none |  | Verified | ✓ |  |
| SUB | bot_sub | nautilus | [Seaswimmer Menu (Bay_Submersible)](../fast-travel/seaswimmer-menu.md) | DD | none | TODO | Needs verification | ✓ | should this require the submarine to leave? choices, choices... |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NL | sub to left | nautilus | left side | cling grip right OR ledge grab right OR run OR clawline right OR drifters  OR faydown OR proficient movement OR swim OR easy [architect, hunter, beast] pogo OR easy [plasmium,voltvessels,flea brew] stall |  | Verified | ✓ |  |
| NL | sub to left | left side | nautilus | swim OR proficient movement OR clawline left OR sharpdart OR run OR faydown OR drifters OR easy [architect, beast,hunter] pogo OR easy [plasmium,voltvessels,flea brew] stall |  | Verified | ✓ |  |
| LR | left <> right | left side | right side | swim OR  clawline right x 2 OR easy [wanderer,hunter, seafarer] voltvessels water pogo x 2 OR (proficient movement AND (easy [reaper,shaman,seafarer,wanderer,beast] pogo OR medium witch pogo OR (easy hazard respawn AND easy architect pogo)))  OR (proficient movement AND (easy hunter pogo OR easy naked pogo) AND easy hazard respawn AND dash right) OR (run AND faydown AND drifters) OR (run AND (clawline right OR sharpdart)) OR (faydown AND easy beast pogo) |  | Verified | ✓ | most likely other ways to cross it |
| LR | left <> right | right side | left side | swim OR  clawline left x 2 OR easy [wanderer,hunter, seafarer] voltvessels water pogo x 2 OR (proficient movement AND (easy [reaper,shaman,seafarer,wanderer,beast] pogo OR medium witch pogo OR (easy hazard respawn AND easy architect pogo)))  OR (proficient movement AND (easy hunter pogo OR easy naked pogo) AND easy hazard respawn AND dash left) OR (run AND faydown AND drifters) OR (run AND (clawline left OR sharpdart)) OR (faydown AND easy beast pogo) |  | Verified | ✓ | most likely other ways to cross it |
| LP | left side <> left p | left side | left platform | faydown AND (dash left OR clawline left OR drifters OR sharpdart OR silksoar OR easy [shaman,beast] pogo) |  | Verified | ✓ |  |
| LP | left side <> left p | left platform | left side | none |  | Verified | ✓ |  |
| LS | left <> shard | left side | shell cache platform | faydown AND (easy [hunter,wanderer,reaper,architect,seafarer,shaman] pogo OR (easy witch pogo AND ledge grab right)) |  | Verified | ✓ |  |
| LS | left <> shard | shell cache platform | left side | none |  | Verified | ✓ |  |
| PS | l platform <> shard | left platform | shell cache platform | faydown |  | Verified | ✓ |  |
| PS | l platform <> shard | shell cache platform | left platform | faydown |  | Verified | ✓ |  |
| SS | s plat <> shard | shell cache platform | snipe cache | none |  | Verified | ✓ |  |
| SR | shell <> right | shell cache platform | right side | none |  | Verified | ✓ |  |
| SR | shell <> right | right side | shell cache platform | faydown AND (easy scuttlebrace OR cling grip either) |  | Verified | ✓ |  |
| GF1 | go fish 1 | nautilus | Fishing Spot 2 | none |  | Verified | ✓ |  |
| GF2 | go fish 2 | left side | Fishing Spot 1 | none |  | Verified | ✓ |  |
| GF3 | go fish 3 | right side | Fishing Spot 1 | none |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Shell Shard Fossil Barnacle large Variant | snipe cache | none |  | Verified | collectible | ✓ |  |
| 2 | Shell Shard Fossil Barnacle Variant | snipe cache | none |  | Verified | collectible | ✓ |  |
| 3 | Greensquib 1 | right side | none |  | Verified | enemy | ✓ |  |
| 4 | Fishing Spot 1 — Bay Kelp Upper | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 5 | Fishing Spot 2 — Bay Kelp Entrance | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Bay_Cave_01 (Bay_Cave_01)](../00-annotations/drowning-depths/bay-cave-01-connections.png)](../00-annotations/drowning-depths/bay-cave-01-connections.png)

### Checks

[![Checks for Bay_Cave_01 (Bay_Cave_01)](../00-annotations/drowning-depths/bay-cave-01-checks.png)](../00-annotations/drowning-depths/bay-cave-01-checks.png)

### Scene

[![Scene for Bay_Cave_01 (Bay_Cave_01)](../00-annotations/drowning-depths/bay-cave-01-scene.png)](../00-annotations/drowning-depths/bay-cave-01-scene.png)

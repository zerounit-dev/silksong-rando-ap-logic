# Blasted Steps Shell / Beast Shard (Coral_36)

**Game ID:** Coral_36

**Contributors:** skai, MayaXTG

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Lore | ✓ |
| S2 | Squirms | ✓ |
| S3 | Beast | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | Left | Lore | [Blasted Steps Thin Long Vertical (Coral_35)](blasted-steps-thin-long-vertical.md) | MR | Nothing |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LS | LoreSquirm | Lore | Squirms | None (falling) |  | Verified | ✓ |  |
| LS | LoreSquirm | Squirms | Lore | silk soar |  | Verified | ✓ | cannot cling to wall |
| SB | SquirmBeast | Squirms | Beast | ((silk soar OR cling grip left OR (easy scuttlebrace AND (faydown OR medium shaman pogo OR hard stepjump OR hard flea brew stall))) AND (spike pogo OR dash left OR (cling grip right AND easy naked pogo)))  OR (cling grip right AND (faydown OR (spike pogo AND (easy [shaman,architect] pogo OR medium [beast,reaper] pogo OR hard witch pogo)))) |  | Verified | ✓ | scuttlebrace stepjump can be nerfed to medium |
| SB | SquirmBeast | Beast | Squirms | None (falling) |  | Verified | ✓ |  |
| BL | BeastLore | Beast | Lore | None (falling) |  | Verified | ✓ | one-way fall (cannot silk soar) |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Shell Shard Cache: Blasted Steps #4 | Beast | none |  | Verified | collectible | ✓ |  |
| 2 | Shell Shard Cache: Blasted Steps #5 | Beast | none |  | Verified | collectible | ✓ |  |
| 3 | Blasted Steps - Judge Nursery Record | Lore | Nothing |  | Verified | lore | ✓ |  |
| 4 | Blasted Steps: Beast Shard | Beast | none |  | Verified | collectible | ✓ |  |
| 5 | Move away from the squirrms | Squirms | prereq Blasted Steps: Beast Shard OR (elite ball knowledge AND easy hazard respawn AND (silk soar OR cling grip either OR (easy scuttlebrace AND (faydown OR hard stepjump OR hard flea brew stall)))) |  | Verified | logic-point | ✓ | scuttlebrace stepjump can be nerfed to medium |
| 6 | Squirrm 1 | Squirms | invalid |  | Verified | enemy | ✓ | cannot be killed |
| 7 | Squirrm 2 | Squirms | needolin AND (silkspear OR sharpdart OR thread storm OR get 4 needle upgrades) |  | Verified | enemy | ✓ | you need at least 2 silk for needolin, then more for skills if necessary |
| 8 | Squirrm 3 | Squirms | invalid |  | Verified | enemy | ✓ | cannot be killed |
| 9 | Squirrm 4 | Squirms | needolin AND (silkspear OR sharpdart OR thread storm OR get 4 needle upgrades) |  | Verified | enemy | ✓ |  |
| 10 | Squirrm 5 | Squirms | needolin AND (silkspear OR sharpdart OR thread storm OR get 4 needle upgrades) |  | Verified | enemy | ✓ |  |
| 11 | Squirrm 6 | Squirms | invalid |  | Verified | enemy | ✓ | cannot be killed |
| 12 | Squirrm 7 | Squirms | (needolin AND (silkspear OR intended [sharpdart] use OR thread storm OR get 4 needle upgrades OR easy [pimpillo,tacks,sting shard,snare setter] use OR (elite ball knowledge AND get 1 needle upgrades AND hit left)))  OR (elite ball knowledge AND prereq Move away from the squirrms AND (easy Snare Setter use OR (easy [tacks, sting shard] use AND get 3 crafting kits) OR hard sting shard use )) |  | Verified | enemy | ✓ | Crafting Kits doesnt support count syntax as of Dec 21, 2026  (easy [tacks, sting shard] use AND Have Progressive Crafting Kit x 3) |
| 13 | Squirrm 8 | Squirms | invalid |  | Verified | enemy | ✓ | cannot be killed |
| 14 | Squirrm 9 | Squirms | needolin AND (silkspear OR sharpdart OR thread storm OR get 4 needle upgrades) |  | Verified | enemy | ✓ |  |
| 15 | Squirrm 10 | Squirms | invalid |  | Verified | enemy | ✓ | cannot be killed |

## Room Images

### Connections

[![Connections for Blasted Steps Shell / Beast Shard (Coral_36)](../00-annotations/blasted-steps/blasted-steps-shell-beast-shard-connections.png)](../00-annotations/blasted-steps/blasted-steps-shell-beast-shard-connections.png)

### Checks

[![Checks for Blasted Steps Shell / Beast Shard (Coral_36)](../00-annotations/blasted-steps/blasted-steps-shell-beast-shard-checks.png)](../00-annotations/blasted-steps/blasted-steps-shell-beast-shard-checks.png)

### Scene

[![Scene for Blasted Steps Shell / Beast Shard (Coral_36)](../00-annotations/blasted-steps/blasted-steps-shell-beast-shard-scene.png)](../00-annotations/blasted-steps/blasted-steps-shell-beast-shard-scene.png)

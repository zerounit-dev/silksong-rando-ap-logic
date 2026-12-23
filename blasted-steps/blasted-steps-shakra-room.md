# Blasted Steps Shakra Room (Coral_12)

**Game ID:** Coral_12

**Contributors:** skai, MayaXTG, Hutyrix, Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Bottom Third (Left) | ✓ |
| S2 | Bottom Third (Right) | ✓ |
| S3 | Middle Third (Bottom) | ✓ |
| S4 | Middle Third (Left) | ✓ |
| S5 | Middle Third (Top) | ✓ |
| S6 | Middle Third (Right) | ✓ |
| S7 | Top Third | ✓ |
| S8 | Top Third (Entrance) | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BL | Bottom Left | Bottom Third (Left) | [Blasted Steps Wide Long Vertical (Coral_03)](blasted-steps-wide-long-vertical.md) | BR | Nothing |  | Verified | ✓ |  |
| R | Right | Middle Third (Right) | [Blasted Steps Steel Soul (Coral_37)](blasted-steps-steel-soul.md) | L | Nothing |  | Verified | ✓ |  |
| TL | Top Left | Top Third (Entrance) | [Blasted Steps Wide Long Vertical (Coral_03)](blasted-steps-wide-long-vertical.md) | MR | Nothing |  | Verified | ✓ |  |
| MS | map shop | Bottom Third (Right) | [Shakra Shop](../wish-shop-menus/shakra-shop.md) | BS | Nothing |  | Verified | ✓ | not a real transition - virtual transition to represent shakra shop access  all shop requirements within, including soul |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BLR | Bottom Third Left to Right | Bottom Third (Left) | Bottom Third (Right) | run right OR Faydown OR Clawline right x 1 OR Flea Brew OR Sharpdart x 1 OR Easy Beast Crest Pogo OR easy beast needle strike OR drifter's cloak |  | Verified | ✓ | You can glide across with the wind |
| BLR | Bottom Third Left to Right | Bottom Third (Right) | Bottom Third (Left) | run left OR Faydown OR Clawline left x 1 OR Flea Brew OR Sharpdart x 1 OR Easy Beast Crest Pogo OR easy beast needle strike |  | Verified | ✓ |  |
| BMB | Bottom to Middle Bottom | Bottom Third (Right) | Middle Third (Bottom) | Cling Grip right OR (Scuttlebrace AND dash left AND medium hazard respawn) OR easy shaman scuttle slide OR Silk Soar x 1 |  | Verified | ✓ |  |
| BMB | Bottom to Middle Bottom | Middle Third (Bottom) | Bottom Third (Right) | Nothing (Falling) |  | Verified | ✓ |  |
| MBT | Middle Bottom to Middle Top | Middle Third (Bottom) | Middle Third (Left) | ((dash left OR Faydown OR Drifters OR Clawline left x 1 OR Sharpdart) AND Cling Grip left) OR (((dash right AND hard scuttlebrace) OR Hard shaman scuttle slide) AND hard hazard respawn) OR ((Hard Scuttlebrace AND Ledge Grab left) OR (Medium Scuttlebrace AND (Flea Brew OR Faydown OR Clawline left x 1) AND Ledge Grab left)) OR Silk Soar |  | Verified | ✓ | I feel like I'm deciphering runes - Maya |
| MBT | Middle Bottom to Middle Top | Middle Third (Left) | Middle Third (Bottom) | Nothing (Falling) |  | Verified | ✓ |  |
| MTE | Middle Top to Middle Entrance | Middle Third (Left) | Middle Third (Top) | Clawline right x 1 OR Faydown OR Scuttlebrace OR Cling Grip right OR Silk Soar OR Sharpdart OR ((Drifter's OR (dash right AND (Flea Brew OR easy shaman pogo)) OR (Flea Brew AND Medium Flea Brew Stall)) AND Ledge Grab right) |  | Verified | ✓ |  |
| MTE | Middle Top to Middle Entrance | Middle Third (Top) | Middle Third (Left) | dash left OR Faydown OR Clawline left x 1 OR  Sharpdart OR (Flea Brew AND Easy Flea Brew Stall) |  | Verified | ✓ |  |
| MTT | Middle Top to Top | Middle Third (Top) | Top Third | Cling Grip right OR Silk Soar OR Easy Scuttlebrace OR (Faydown AND (cling grip left OR easy pogo off [driznit,Winged Pilgrim Bellbearer])) OR (cling grip right AND hard pogo off Winged Pilgrim Bellbearer) |  | Verified | ✓ |  |
| MTT | Middle Top to Top | Top Third | Middle Third (Top) | Nothing (Falling) |  | Verified | ✓ |  |
| TTE | Top to Top Entrance | Top Third | Top Third (Entrance) | Nothing |  | Verified | ✓ |  |
| TTE | Top to Top Entrance | Top Third (Entrance) | Top Third | dash Right OR Faydown OR Clawline Right x 1 OR Sharpdart OR Flea Brew   OR cling grip right OR hard hazard respawn (alternative setup, geo found it, quite useless tho) OR easy [reaper,beast,shaman] pogo OR (easy [hunter,wanderer,witch,architect] pogo AND ledge grab right) OR medium [hunter, wanderer, seafarer] pogo OR hard [witch,architect] pogo OR medium naked pogo OR (easy naked pogo AND ledge grab right) |  | Verified | ✓ | 16/11/26 - Added Itemless syntax for Rosary Cache from Top Third Entrance ~Hutyrix  17/11/26 - Fixed the invered directions -Pyxl  Dec 15, added seafarer |
| MTR | Middle Top to Right | Middle Third (Top) | Middle Third (Right) | none (falling) |  | Verified | ✓ |  |
| MTR | Middle Top to Right | Middle Third (Right) | Middle Third (Top) | easy silk soar cancel x 1 OR  (faydown AND (ledge grab left OR cling grip either OR easy scuttlebrace)) OR (cling grip both AND (dash left OR easy beast charge OR drifters)) OR (cling grip right AND (sharpdart OR clawline left x 1 OR (dash left AND (ledge grab left )))) OR (cling grip left AND dash left AND medium heal stall AND medium damage boost x 2 (off boulder)) OR (medium damage boost x 2 AND medium drill crystal pogo AND (clawline left OR sharpdart OR faydown OR (cling grip left AND (drifters OR dash left)) OR (ledge grab left AND (drifters OR medium plasmium stall x 2)))) OR (cling grip right AND hard damage boost x 2 AND hard plasmium stall x 3) |  | Verified | ✓ | (faydown AND ledge grab left) |
| ER1 | Entrance Rando Con 1 | Top Third (Entrance) | Middle Third (Left) | none (falling) |  | Verified | ✓ | useful in ER, also makes shakra free |
| ER2 | Entrance Rando Con 2 | Bottom Third (Left) | Top Third (Entrance) | silk soar x 1 |  | Verified | ✓ | useful in ER, and with restricted silk economy |
| ER2 | Entrance Rando Con 2 | Top Third (Entrance) | Bottom Third (Left) | none (falling) |  | Verified | ✓ | useful in ER |
| ER3 | Entrance Rando Con 3 | Middle Third (Bottom) | Bottom Third (Left) | none (falling) |  | Verified | ✓ | useful in ER |
| ER4 | Entrance Rando Con 4 | Middle Third (Right) | Middle Third (Bottom) | faydown OR drifters OR dash left OR clawline left x 1 OR sharpdart OR easy [hunter,beast,architect] pogo OR easy [voltvessels,flea brew,plasmium] stall x 3 |  | Verified | ✓ | useful in ER |
| ER5 | Entrance Rando Con 5 | Middle Third (Right) | Bottom Third (Right) | proficient movement OR run left (precise falling) |  | Verified | ✓ | useful in ER, items that work for ER4 are skipped |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Blasted Steps: Rosary Cache Above Shakra | Middle Third (Right) | none |  | Verified | collectible | ✓ | This may need moving  It can be destroyed through a wall, even if wall is unbreakable via breakable wall randomizer! That's why Rosary Cache is made of oneways |
| 2 | Judge 1 | Middle Third (Left) | none |  | Verified | enemy | ✓ | Gets replaced with a void variant in act 3 |
| 3 | Driznit 1 | Middle Third (Bottom) | none |  | Verified | enemy | ✓ | Technically inside Right but can be reached in Bottom |
| 4 | Driznit 2 | Middle Third (Bottom) | invalid |  | Verified | enemy | ✓ | marked as invalid, pretty sure this enemy doesn't exist |
| 5 | Pilgrim Hiker 1 | Middle Third (Top) | none |  | Verified | enemy | ✓ |  |
| 6 | Pharlid 1 | Top Third | invalid |  | Verified | enemy | ✓ | Disabled; no activation found.  marked as invalid, pretty sure this enemy doesn't exist |
| 7 | Winged Pilgrim Bellbearer 1 | Middle Third (Top) | none |  | Verified | enemy | ✓ |  |
| 8 | Judge 2 | Top Third | Normal World |  | Verified | enemy | ✓ | old syntax: none & Gets replaced with a void variant in act 3 |
| 9 | Void Mass 1 | Middle Third (Left) | Thread World |  | Verified | enemy | ✓ |  |
| 10 | Sandcarver 1 | Bottom Third (Left) | Combat requirements |  | Verified | enemy |  |  |
| 11 | Sandcarver 2 | Bottom Third (Right) | Combat requirements |  | Verified | enemy |  |  |

## Notes

why Third

room is currently reworked! do not report/change anything during next 24 hours - Hutyrix

## Room Images

### Connections

[![Connections for Blasted Steps Shakra Room (Coral_12)](../00-annotations/blasted-steps/blasted-steps-shakra-room-connections.png)](../00-annotations/blasted-steps/blasted-steps-shakra-room-connections.png)

### Checks

[![Checks for Blasted Steps Shakra Room (Coral_12)](../00-annotations/blasted-steps/blasted-steps-shakra-room-checks.png)](../00-annotations/blasted-steps/blasted-steps-shakra-room-checks.png)

### Scene

[![Scene for Blasted Steps Shakra Room (Coral_12)](../00-annotations/blasted-steps/blasted-steps-shakra-room-scene.png)](../00-annotations/blasted-steps/blasted-steps-shakra-room-scene.png)

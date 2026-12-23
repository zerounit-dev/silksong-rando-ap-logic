# Mount Fay Entrance (Peak_01)

**Game ID:** Peak_01

**Contributors:** Pyxl, Hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Slab Spool Room | ✓ |
| S2 | Slab Side Room Lower | ✓ |
| S3 | Slab Side Room Upper | ✓ |
| S4 | lower Entrance | ✓ |
| S5 | Lower Left Exit | ✓ |
| S6 | Lower Middle Left Exit | ✓ |
| S7 | Upper Middle Left Exit | ✓ |
| S8 | Upper Left Exit | ✓ |
| S9 | Shell Shard Ledge | ✓ |
| S10 | Ceiling Exits | ✓ |
| S11 | God cursed me to add more subrooms | ✓ |

## Explanations

| Name | Reference | Notes |
| --- | --- | --- |
| [Mount Fay &#45; Silk Soar to Top](https://youtu.be/WZreNF402bI) | Mount Fay &#45; Silk Soar to Top | First segment of the video&#46; Without entrance rando&#44; you can go too Upper Middle Left Exit&#44; and then C1 Ceiling Exit&#46; It&#39;s probably safer&#33; |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LSR | right3 | Slab Spool Room | [Slab Flea Prison (Slab_13)](../the-slab/slab-flea-prison.md) | L | None |  | Verified | ✓ |  |
| C2 | top2 | Ceiling Exits | [Mount Fay Right Side Middle Room (Peak_07)](mount-fay-right-side-middle-room.md) | F2 | Silk Soar |  | Verified | ✓ |  |
| C3 | top3 | Ceiling Exits | [Mount Fay Right Side Middle Room (Peak_07)](mount-fay-right-side-middle-room.md) | F3 | Hard Silk Soar Cancel AND Elite Ball Knowledge |  | Verified | ✓ | Old logic: Silk Soar AND Proficient Movement |
| C4 | top4 | Ceiling Exits | [Mount Fay Right Side Middle Room (Peak_07)](mount-fay-right-side-middle-room.md) | F4 | Invalid |  | Verified | ✓ | Just leads to f3 instead of f4 like intended |
| DU | Dummy | Ceiling Exits | [Mount Fay Right Side Middle Room (Peak_07)](mount-fay-right-side-middle-room.md) | F5 | Invalid |  | Verified |  |  |
| UL | left1 | Upper Left Exit | [Mount Fay Shakra (Peak_02)](mount-fay-shakra.md) | UR | None |  | Verified | ✓ |  |
| LL | left4 | Lower Left Exit | [Mount Fay Shakra (Peak_02)](mount-fay-shakra.md) | LR | None |  | Verified | ✓ |  |
| LML | left3 | Lower Middle Left Exit | [Mount Fay Shakra (Peak_02)](mount-fay-shakra.md) | LMR | None |  | Verified | ✓ |  |
| UML | left2 | Upper Middle Left Exit | [Mount Fay Shakra (Peak_02)](mount-fay-shakra.md) | UMR | None |  | Verified | ✓ |  |
| USR | right1 | Slab Side Room Upper | [Slab Arena (Slab_16)](../the-slab/slab-arena.md) | L | None |  | Verified | ✓ |  |
| C1 | top1 | Ceiling Exits | [Mount Fay Right Side Middle Room (Peak_07)](mount-fay-right-side-middle-room.md) | F1 | ( Cling Grip Left AND ( ( Clawline Right AND Clawline Left ) OR ( Faydown Cloak AND DRifters Cloak AND Dash Right ) OR ( Drifters Cloak AND Sharpdart AND ( Proficient Movement AND Spike Pogo ) AND Hard air bind Stall AND Hard Cocoon Skip AND Entrance randomizer off) ) AND intended Pogo off driftlin ) OR Silk Soar |  | Verified | ✓ |  |
| MSR | right2 | Slab Side Room Lower | [Slab Chilly Prison (Slab_15)](../the-slab/slab-chilly-prison.md) | L | None |  | Verified | ✓ |  |
| LR | right4 | lower Entrance | [Slab Bellway (Slab_06)](../the-slab/slab-bellway.md) | L | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SL | Slab Connection | Slab Side Room Upper | Slab Side Room Lower | None |  | Verified | ✓ |  |
| SL | Slab Connection | Slab Side Room Lower | Slab Side Room Upper | Cling Grip left OR Scuttlebrace OR Silk Soar OR ( Cling Grip Right AND Faydown Cloak ) |  | Verified | ✓ |  |
| LC | Lower Crossing | lower Entrance | Lower Left Exit | Silk Soar OR Clawline Left OR ( Faydown Cloak  AND medium air bind Stall AND (Ledge Grab left OR cling grip left) ) OR ( Sharpdart AND Drifters Cloak AND Proficient movement ) OR hard shaman scuttle slide |  | Verified | ✓ |  |
| LC | Lower Crossing | Lower Left Exit | lower Entrance | Cling Grip right OR Silk Soar OR Clawline right OR Faydown Cloak OR ( Dash right AND ( Sprint Right OR Drifters Cloak OR Sharpdart OR easy Beast Crest pogo OR Medium air bind Stall ) ) OR easy shaman scuttle slide |  | Verified | ✓ |  |
| LL | Lower Ledge | Lower Left Exit | Lower Middle Left Exit | Silk Soar OR ( Faydown Cloak AND ( Cling Grip left OR ( medium air bind Stall AND Scuttlebrace ) ) ) |  | Verified | ✓ |  |
| LL | Lower Ledge | Lower Middle Left Exit | Lower Left Exit | None |  | Verified | ✓ |  |
| MC | Middle Crossing | Lower Middle Left Exit | Shell Shard Ledge | ( Cling Grip Right AND ( ( Clawline Right OR Drifters Cloak OR ( Faydown Cloak AND ( Dash Right OR Sharpdart ) ) ) OR ( Medium Reaper Crest pogo AND Faydown Cloak AND Clawline Right AND ( Proficient Movement AND Spike Pogo ) ) ) ) OR ( Clawline right AND Faydown Cloak AND ( Medium reaper pogo OR Medium wanderer pogo OR medium Beast pogo OR medium architect pogo OR medium witch pogo OR medium shaman pogo )AND Proficient movement AND Spike pogo) OR ( Faydown AND Clawline left AND Sprint right AND Cling grip both ) OR ( medium shaman pogo AND Clawline both AND ledge grab right ) OR (hard hunter heal stall AND dash both AND ledge grab both AND cling grip right AND intended pogo off driftlin) |  | Verified | ✓ | tweaked "soul of" requirement into intended pogo requirement instead |
| MC | Middle Crossing | Shell Shard Ledge | Lower Middle Left Exit | Clawline Left OR Silk Soar OR Drifters Cloak OR ( Dash Left AND Faydown Cloak ) |  | Verified | ✓ |  |
| SS | Silk Soar Shards | lower Entrance | Shell Shard Ledge | &#40;proficient movement AND faydown AND clawline left AND cling grip left&#41;  OR &#40;elite ball knowledge AND silk soar (see [Mount Fay &#45; Silk Soar to Top](https://youtu.be/WZreNF402bI))&#41; |  | Verified | ✓ |  |
| SS | Silk Soar Shards | Shell Shard Ledge | lower Entrance | ledge grab right OR cling grip right OR clawline right OR dash right OR sharpdart OR faydown OR drifters OR easy [hunter,beast, architect] pogo OR (medium naked pogo AND medium damage boost) OR easy flea brew stall 2 OR easy [voltvessels,plasmium] stall 3 OR (run both AND CBT hazard respawn (inconsistent turnaround, but if you know where hazard respawns are, you can get a 2nd/3rd try. Too hard to write as "proficient movement")) |  | Verified | ✓ | old logic: none. Needs refinement  Refined, Dec 14 2026. Possible with delvers, but it's so hard and painful after failing (ER drops) that i'm not gonna write it, even as cbt. |
| TA | The Ascent | Lower Middle Left Exit | Upper Middle Left Exit | Silk Soar OR ( ( Cling Grip Both AND ( Clawline Both OR ( Faydown Cloak AND Drifters Cloak ) OR ( Sharpdart AND Drifters Cloak AND Hard Cocoon Skip AND ( Sprint Both OR hard flintslate stall ) ) ) ) AND intended pogo off driftlin ) OR ( Clawline both AND Cling grip left AND Faydown Cloak AND ( Medium reaper pogo OR Medium wanderer pogo OR medium Beast pogo OR medium architect pogo OR medium witch pogo OR medium shaman pogo )AND Proficient movement AND Spike pogo) |  | Verified | ✓ |  |
| TA | The Ascent | Upper Middle Left Exit | Lower Middle Left Exit | cloaked OR (medium naked pogo AND medium damage boost 2) |  | Verified | ✓ |  |
| SH | Shortcut | Upper Middle Left Exit | Upper Left Exit | Faydown Cloak OR Silk Soar OR ( complete Breakable Wall - Mount Fay Entrance AND ( Cling Grip Either OR Scuttlebrace OR ( Easy Beast Crest pogo AND Medium air bind Stall AND Ledge Grab Either ) ) ) |  | Verified | ✓ |  |
| SH | Shortcut | Upper Left Exit | Upper Middle Left Exit | None |  | Verified | ✓ |  |
| DR | Drop | Upper Middle Left Exit | Shell Shard Ledge | cloaked OR (medium naked pogo AND medium damage boost 2) |  | Verified | ✓ | changed to upper middle left exit - Hutyrix |
| DR | Drop | Shell Shard Ledge | Upper Middle Left Exit | Silk Soar AND &#40;faydown OR medium damage boost 2 &#41; (see [Mount Fay &#45; Silk Soar to Top](https://youtu.be/WZreNF402bI)) |  | Verified | ✓ | changed to upper middle left exit - Hutyrix |
| CE | Celing Exits | Upper Left Exit | Ceiling Exits | ( Cling Grip Left AND ( ( Clawline Right AND Clawline Left ) OR ( Faydown Cloak AND DRifters Cloak AND Dash Right ) OR ( Drifters Cloak AND Sharpdart AND ( Proficient Movement AND Spike Pogo ) AND Hard air bind Stall AND Hard Cocoon Skip ) ) AND intended Pogo off driftlin ) OR Silk Soar |  | Verified | ✓ |  |
| CE | Celing Exits | Ceiling Exits | Upper Left Exit | dash left OR Faydown Cloak OR Easy Hunter pogo OR ( ( ( ( Hard plasmium stall OR Hard Cross stitch stall x 5 OR Hard Pale Nails stall x 5) AND Ledge grab Left ) OR Easy Flea Brew Stall OR Easy VoltVessels Stall ) AND intended pogo off driftlin ) OR Clawline left OR Drifters Cloak OR Easy Beast pogo OR Medium Architect pogo |  | Verified | ✓ |  |
| FA | Fallin | Ceiling Exits | Upper Middle Left Exit | None |  | Verified | ✓ | possible to not get freeze damage while naked from warm bench |
| CS1 | Cursed skip 1 | Upper Middle Left Exit | God cursed me to add more subrooms | Clawline Right AND Drifters cloak AND Cling grip right AND easy Flea brew stall AND Proficient movement |  | Verified | ✓ |  |
| CS1 | Cursed skip 1 | God cursed me to add more subrooms | Upper Middle Left Exit | clawline left |  | Verified | ✓ |  |
| NCS | Not Cursed skip | Upper Left Exit | God cursed me to add more subrooms | Clawline right x 5 OR ( Sharpdart x 2 AND Drifters cloak ) |  | Verified | ✓ |  |
| TTS | To the sky | God cursed me to add more subrooms | Ceiling Exits | cling grip right AND Clawline left AND Cling grip left |  | Verified | ✓ |  |
| EBK | Elite ball knowledge | lower Entrance | Ceiling Exits | elite ball knowledge AND silk soar (see [Mount Fay &#45; Silk Soar to Top](https://youtu.be/WZreNF402bI)) |  | Verified | ✓ |  |
| EBK | Elite ball knowledge | Ceiling Exits | lower Entrance | faydown OR (elite ball knowledge AND (hard [hunter,beast,architect] pogo OR clawline right OR sharpdart OR drifters OR (hard naked pogo AND hard damage boost 3))) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Mount Fay - Shell shard cache #1 | Shell Shard Ledge | None |  | Verified | resource | ✓ |  |
| 2 | Mount Fay - Shell shard cache #2 | Shell Shard Ledge | None |  | Verified | resource | ✓ |  |
| 3 | The Slab - Spool Fragment | Slab Spool Room | silk soar OR cling grip left OR (cling grip right AND (proficient movement OR faydown)) OR (faydown AND easy scuttlebrace) |  | Verified | collectible | ✓ | Duplicate check name for spool fragment?   the one shown in "Slab flea prison" was a placeholder till i did this room, remove other one if still present - Pyxl |
| 4 | Breakable Wall - Mount Fay Entrance | Upper Left Exit | None |  | Verified | blockade | ✓ |  |
| 5 | Driftlin 1 | Upper Left Exit | ( Cling Grip Left AND ( ( Clawline Right AND Clawline Left ) OR ( Faydown Cloak AND DRifters Cloak AND Dash Right ) OR ( Drifters Cloak AND Sharpdart AND ( Proficient Movement AND Spike Pogo ) AND Hard Air Bind Stall AND Hard Cocoon Skip ) ) AND intended Pogo off driftlin ) OR Silk Soar |  | Verified | enemy | ✓ |  |
| 6 | Driftlin 2 | Upper Left Exit | ( Cling Grip Left AND ( ( Clawline Right AND Clawline Left ) OR ( Faydown Cloak AND DRifters Cloak AND Dash Right ) OR ( Drifters Cloak AND Sharpdart AND ( Proficient Movement AND Spike Pogo ) AND Hard Air Bind Stall AND Hard Cocoon Skip ) ) AND intended Pogo off driftlin ) OR Silk Soar |  | Verified | enemy | ✓ |  |
| 7 | Driftlin 3 | Upper Left Exit | ( Cling Grip Left AND ( ( Clawline Right AND Clawline Left ) OR ( Faydown Cloak AND DRifters Cloak AND Dash Right ) OR ( Drifters Cloak AND Sharpdart AND ( Proficient Movement AND Spike Pogo ) AND Hard Air Bind Stall AND Hard Cocoon Skip ) ) AND intended Pogo off driftlin ) OR Silk Soar |  | Verified | enemy | ✓ |  |
| 8 | Driftlin 4 | Lower Middle Left Exit | Silk Soar OR ( ( Cling Grip Both AND ( Clawline Both OR ( Faydown Cloak AND Drifters Cloak ) OR ( Sharpdart AND Drifters Cloak AND Hard Cocoon Skip AND ( Sprint Both OR hard flintslate stall ) ) ) ) AND intended pogo off driftlin ) |  | Verified | enemy | ✓ |  |
| 9 | Driftlin 5 | Lower Middle Left Exit | Silk Soar OR ( ( Cling Grip Both AND ( Clawline Both OR ( Faydown Cloak AND Drifters Cloak ) OR ( Sharpdart AND Drifters Cloak AND Hard Cocoon Skip AND ( Sprint Both OR hard flintslate stall ) ) ) ) AND intended pogo off driftlin ) |  | Verified | enemy | ✓ |  |
| 10 | Driftlin 6 | Lower Middle Left Exit | Silk Soar OR ( ( Cling Grip Both AND ( Clawline Both OR ( Faydown Cloak AND Drifters Cloak ) OR ( Sharpdart AND Drifters Cloak AND Hard Cocoon Skip AND ( Sprint Both OR hard flintslate stall ) ) ) ) AND intended pogo off driftlin ) |  | Verified | enemy | ✓ |  |
| 11 | Driftlin 7 | Lower Middle Left Exit | Silk Soar OR ( ( Cling Grip Both AND ( Clawline Both OR ( Faydown Cloak AND Drifters Cloak ) OR ( Sharpdart AND Drifters Cloak AND Hard Cocoon Skip AND ( Sprint Both OR hard flintslate stall) ) ) ) AND intended pogo off driftlin ) |  | Verified | enemy | ✓ |  |

## Notes

this room sucks so damn much and it still gets more reports than any other room i swear, fix the like 20 reports for this room

## Room Images

### Connections

[![Connections for Mount Fay Entrance (Peak_01)](../00-annotations/mount-fay/mount-fay-entrance-connections.png)](../00-annotations/mount-fay/mount-fay-entrance-connections.png)

### Checks

[![Checks for Mount Fay Entrance (Peak_01)](../00-annotations/mount-fay/mount-fay-entrance-checks.png)](../00-annotations/mount-fay/mount-fay-entrance-checks.png)

### Scene

[![Scene for Mount Fay Entrance (Peak_01)](../00-annotations/mount-fay/mount-fay-entrance-scene.png)](../00-annotations/mount-fay/mount-fay-entrance-scene.png)

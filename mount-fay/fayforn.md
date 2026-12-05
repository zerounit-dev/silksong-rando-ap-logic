# FayForn (Peak_08b)

**Game ID:** Peak_08b

**Contributors:** Pyxl, Hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Lower Entrance | ✓ |
| S2 | Fayforn | ✓ |
| S3 | Left Exit | ✓ |
| S4 | Drop | ✓ |
| S5 | Bench Entrance | ✓ |
| S6 | Left Exit Inner | ✓ |

## Explanations

| Name | Reference | Notes |
| --- | --- | --- |
| [Mount Fay &#45; Silk Soar to Top](https://youtu.be/WZreNF402bI) | Mount Fay &#45; Silk Soar to Top | Last segment of the video&#46; |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L2 | left2 | Bench Entrance | [Mount Fay Peak Bench (Peak_12)](mount-fay-peak-bench.md) | R | None |  | Verified | ✓ |  |
| F3 | bot6 | Drop | [Mount Fay Right Side Middle Room (Peak_07)](mount-fay-right-side-middle-room.md) | C3 | Invalid |  | Verified | ✓ | Leads to C2 instead of C3 as intended |
| L1 | left1 | Left Exit Inner | [Mount Fay Upper Slope (Peak_08)](mount-fay-upper-slope.md) | R | None |  | Verified | ✓ |  |
| F1 | bot4 | Lower Entrance | [Mount Fay Right Side Middle Room (Peak_07)](mount-fay-right-side-middle-room.md) | C1 | None |  | Verified | ✓ |  |
| F2 | bot5 | Drop | [Mount Fay Right Side Middle Room (Peak_07)](mount-fay-right-side-middle-room.md) | C2 | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WT | Wind Tunnel Acsent | Lower Entrance | Fayforn | ( Drifters Cloak AND ( Cling Grip Right OR Scuttlebrace OR Silk Soar ) )  OR (drifters AND faydown AND cling grip left) |  | Verified | ✓ | kinda useless syntax. but it doesn't hurt |
| WT2 | Wind TUnnel 2 | Lower Entrance | Left Exit | ( Drifters Cloak AND ( Cling Grip Right OR Scuttlebrace OR Silk Soar ) )  OR (drifters AND faydown AND cling grip left) OR (easy silk soar cancel x 2 AND (faydown OR cling grip right OR easy scuttlebrace)) |  | Verified | ✓ |  |
| DR1 | Drop 1 | Fayforn | Bench Entrance | None (falling) |  | Verified | ✓ |  |
| DR1 | Drop 1 | Bench Entrance | Fayforn | (( Cling Grip Left OR Silk Soar ) AND Faydown Cloak ) OR easy silk soar cancel x 1 |  | Verified | ✓ | old logic: Silk Soar |
| DR2 | Drop 2 | Bench Entrance | Drop | None (falling) |  | Verified | ✓ |  |
| CR | Crossing | Left Exit | Fayforn | Drifters Cloak  OR (faydown AND (cling grip left OR easy scuttlebrace)) OR (proficient movement AND cling grip left AND dash right AND clawline left x 1 AND (cling grip right OR easy scuttlebrace)) |  | Verified | ✓ | old logic: Drifters |
| CR | Crossing | Fayforn | Left Exit | Dash Left OR Sprint Left OR Drifters Cloak OR Faydown Cloak OR Clawline Left OR Sharpdart  OR easy [hunter,reaper,beast,witch,architect] pogo OR medium shaman pogo OR easy wanderer charge |  | Verified | ✓ | OR easy naked pogo.  you can't really reach fayforn naked tho |
| BL | drop | Bench Entrance | Lower Entrance | none |  | Verified | ✓ |  |
| BL | drop | Lower Entrance | Bench Entrance | &#40;elite ball knowledge AND easy silk soar cancel x 2 (see [Mount Fay &#45; Silk Soar to Top](https://youtu.be/WZreNF402bI))&#41; |  | Verified | ✓ | old logic: Silk Soar |
| WBL | Workbench to Left | Bench Entrance | Left Exit | drifters OR (easy silk soar cancel x 1 AND (faydown OR cling grip right OR easy scuttlebrace)) |  | Verified | ✓ | new! |
| WT2 | Wind Tunnel 2 | Left Exit | Lower Entrance | clawline right x 7 OR faydown OR (dash right AND ((clawline left x 1 AND cling grip left) OR easy [reaper,witch,architect,shaman] pogo OR medium wanderer pogo OR (elite ball knowledge AND (cloaked OR hard damage boost x 3 (there is a tight spot you can jump on, so only dash right is enough, even naked, but with damage tanks from freezing))))) |  | Verified | ✓ | new! |
| WT3 | Wind Tunnel 3 | Left Exit | Drop | faydown OR (medium shaman pogo AND (clawline right x 7 OR (dash right AND ledge grab right))) |  | Verified | ✓ | new! |
| LEC | Left Exit Connector | Left Exit | Left Exit Inner | Silk Soar OR Faydown Cloak OR (elite ball knowledge AND medium shaman pogo AND (cling grip left OR ledge grab left (weaver heat source pogo))) |  | Verified | ✓ | new EBK! |
| LEC | Left Exit Connector | Left Exit Inner | Left Exit | none (Falling) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Faydown Cloak | Fayforn | Needolin |  | Verified | collectible | ✓ |  |
| 2 | Mister Mushroom Meeting Mount Fay | Fayforn | after THE Mister Mushroom Meeting The Slab |  | Verified | event | ✓ | needolin not required - he's talking to the fayforn |
| 3 | Weaver Servitor Broken 1 | Left Exit | None |  | Verified | enemy | ✓ |  |

## Notes

MASSIVE overhaul - silk soar cancel skips, drifters is never hard required, new subroomtranstions for ER support, and new weaver heat source pogo - Hutyrix 11/29/26

## Room Images

### Connections

[![Connections for FayForn (Peak_08b)](../00-annotations/mount-fay/fayforn-connections.png)](../00-annotations/mount-fay/fayforn-connections.png)

### Checks

[![Checks for FayForn (Peak_08b)](../00-annotations/mount-fay/fayforn-checks.png)](../00-annotations/mount-fay/fayforn-checks.png)

### Scene

[![Scene for FayForn (Peak_08b)](../00-annotations/mount-fay/fayforn-scene.png)](../00-annotations/mount-fay/fayforn-scene.png)

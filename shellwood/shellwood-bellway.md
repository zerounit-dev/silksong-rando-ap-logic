# Shellwood Bellway (Shellwood_19)

**Game ID:** Shellwood_19

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Left Puddle | ✓ |
| S2 | Right Puddle | ✓ |
| S3 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | Right Puddle | [Shellwood Lower Left Tall Room (Shellwood_03)](shellwood-lower-left-tall-room.md) | UL | None |  | Verified | ✓ |  |
| L | left1 | Left Puddle | [Shellwood Bellshrine (Bellshrine_03)](shellwood-bellshrine.md) | R | ( bellshrinesanity off AND activate bellshrine switch IN shellwood bellshrine )  OR ( bellshrinesanity on AND have bell shellwood ) |  | Verified | ✓ | Might also need switch from other side, needs testing |
| BB | door_fastTravelExit | Right Puddle | [Bellway Menu](../fast-travel/bellway-menu.md) | SW | Unlock Shellwood Bellway |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PU | Puddle | Left Puddle | Right Puddle | Swim OR Dash Right OR Sprint Right OR Clawline Right OR Sharpdart OR Easy Beast Crest pogo OR Drifters Cloak OR Faydown Cloak OR Easy hunter pogo OR Easy wanderer charge OR Easy reaper charge OR Easy architect pogo OR easy witch charge OR ( Hard shaman pogo AND ( Ledge grab Right OR Cling grip Right ) ) OR ( Cling grip left AND ( Cling grip Right OR ledge grab right ) ) OR medium rune rage stall OR Easy pale nails stall x 2 OR easy thread storm stall OR Easy reserve bind stall OR easy cross stitch stall x 2 OR Easy flintslate stall x 2 OR easy plasmium stall OR easy flea brew stall OR easy voltvessels stall OR easy naked pogo |  | Verified | ✓ | (Easy air bind stall x 2 AND Have tool reserve Bind) will require 18 silk for this skip. New syntax, which is "easy reserve bind stall" requires only 9! -Hutyrix, 16/11 |
| PU | Puddle | Right Puddle | Left Puddle | Swim OR Dash Left OR Sprint Left OR Clawline Left OR Sharpdart OR Easy Beast Crest pogo OR Drifters Cloak OR Faydown Cloak OR Easy hunter pogo OR Easy wanderer charge OR Easy reaper charge OR Easy architect pogo OR easy witch charge OR ( Hard shaman pogo AND ( Ledge grab Left OR Cling grip Left ) ) OR ( Cling grip Right AND ( Cling grip Left OR ledge grab Left ) ) OR medium rune rage stall OR Easy pale nails stall x 2 OR easy thread storm stall OR Easy reserve bind stall OR easy cross stitch stall x 2 OR Easy flintslate stall x 2 OR easy plasmium stall OR easy flea brew stall OR easy voltvessels stall OR easy naked pogo |  | Verified | ✓ | same as above, Hutyrix |
| F1 | Fishing | Left Puddle | Fishing Spot 1 | None |  | Verified |  |  |
| F2 | Fishing 2 | Right Puddle | Fishing Spot 1 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Shellwood Bellway | Right Puddle | Unlock Bellway Rosary Lock |  | Verified | travel | ✓ |  |
| 2 | Bellway Rosary Lock | Right Puddle | Spend 40 Rosaries |  | Verified | lock | ✓ |  |
| 3 | Fishing Spot 1 — Shellwood High | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

Updated 14/11 - Pyxl

## Room Images

### Connections

[![Connections for Shellwood Bellway (Shellwood_19)](../00-annotations/shellwood/shellwood-bellway-connections.png)](../00-annotations/shellwood/shellwood-bellway-connections.png)

### Checks

[![Checks for Shellwood Bellway (Shellwood_19)](../00-annotations/shellwood/shellwood-bellway-checks.png)](../00-annotations/shellwood/shellwood-bellway-checks.png)

### Scene

[![Scene for Shellwood Bellway (Shellwood_19)](../00-annotations/shellwood/shellwood-bellway-scene.png)](../00-annotations/shellwood/shellwood-bellway-scene.png)

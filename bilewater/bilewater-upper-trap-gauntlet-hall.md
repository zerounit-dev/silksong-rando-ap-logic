# Bilewater Upper Trap Gauntlet Hall (Shadow_12)

**Game ID:** Shadow_12

**Contributors:** Herchey, Hutyrix and John Madden

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | top floor | ✓ |
| S2 | right door | ✓ |
| S3 | left door | ✓ |
| S4 | mid rightmost | ✓ |
| S5 | mid | ✓ |
| S6 | y no plat | ✓ |
| S7 | Fishing Spot 1 | ✓ |
| S8 | Fishing Spot 2 | ✓ |

- **y no plat:** added to account for random enemy spawns - hero, 12/8

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right | right door | [Bilewater Vertical Sac Pogo Room (Shadow_19)](bilewater-vertical-sac-pogo-room.md) | UL | run OR clawline right x 6 OR sharpdart x 6 OR drifter's cloak OR faydown cloak OR swim |  | Verified | ✓ | Sharpdart requires 6 uses == 24 silk, so you'd need to farm the little shits to get across with ONLY this. ============== Add which enemy souls  you can farm the silk with, Pyxl 23/11 |
| L | left | left door | [Bilewater Groal Arena (Shadow_18)](bilewater-groal-arena.md) | R | faydown cloak OR ((ledge grab left OR cling grip left OR silk soar) AND (run OR clawline left OR sharpdart x 6 OR sharpdart x 6 OR drifter's cloak OR swim)) |  | Verified | ✓ | Sharpdart requires 6 uses == 24 silk, so you'd need to farm the little shits to get across with ONLY this. ============== Add which enemy souls  you can farm the silk with, Pyxl 23/11 |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RM | right to mid | right door | mid rightmost | ledge grab left OR faydown cloak OR cling grip left OR easy [hunter,wanderer] voltwater pogo x 1 |  | Verified | ✓ | I'm not doing this today. Voltvessel water pogo crusade here 17/11 |
| RM | right to mid | mid rightmost | right door | none |  | Verified | ✓ |  |
| RT | right to top | right door | top floor | silk soar |  | Verified | ✓ |  |
| RT | right to top | top floor | right door | none |  | Verified | ✓ |  |
| MRM | mid right to mid | mid rightmost | mid | swim OR run OR drifter's cloak OR faydown cloak OR clawline left x 2 |  | Verified | ✓ |  |
| MRM | mid right to mid | mid | mid rightmost | swim OR run OR drifter's cloak OR faydown cloak OR clawline right x 2 |  | Verified | ✓ |  |
| LM | left to mid | mid | left door | swim OR run OR clawline left x 3 OR faydown cloak OR swim OR drifter's cloak |  | Verified | ✓ |  |
| LM | left to mid | left door | mid | swim OR run OR clawline right x 3 OR sharpdart x 3 OR faydown cloak OR swim OR drifter's cloak |  | Verified | ✓ |  |
| GF1 | go fish 1 | left door | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |
| GF2 | go fish 2 | mid rightmost | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |
| GF3 | go fish 3 | right door | Fishing Spot 2 | none (fishing) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Stilkin 1 | mid | none |  | Verified | enemy | ✓ | two stilkin can spawn anywhere in a pool of six locations  drops to one that can spawn at one of six points after groal defeat |
| 2 | Stilkin 2 | mid | invalid (before groal defeat) |  | Verified | enemy | ✓ | Spawn conditions: swampMuckmanTallInvades=false |
| 3 | Stilkin Trapper 1 | mid | after THE boss groal the great |  | Verified | enemy | ✓ | swampMuckmanTallInvades == true  Spawn conditions: swampMuckmanTallInvades=true |
| 4 | Stilkin Trapper 2 | mid | after THE boss groal the great |  | Verified | enemy | ✓ | swampMuckmanTallInvades == true  Spawn conditions: swampMuckmanTallInvades=true |
| 5 | Swamp Squit 1 | mid rightmost | none (random point spawn) |  | Verified | enemy | ✓ | two squit can spawn anywhere in a pool of six locations |
| 6 | Swamp Squit 2 | mid | none (random point spawn) |  | Verified | enemy | ✓ |  |
| 7 | Miremite 1 | top floor | none (random point spawn) |  | Verified | enemy | ✓ |  |
| 8 | Stilkin Spawner 1 |  |  |  |  | spawner | ✓ |  |
| 9 | Stilkin Spawner 2 |  |  |  |  | spawner | ✓ |  |
| 10 | Stilkin Spawner 3 |  |  |  |  | spawner | ✓ |  |
| 11 | Stilkin Spawner 4 |  |  |  |  | spawner | ✓ |  |
| 12 | Stilkin Spawner 5 |  |  |  |  | spawner | ✓ |  |
| 13 | Stilkin Spawner 6 |  |  |  |  | spawner | ✓ |  |
| 14 | Stilkin Spawner 7 |  |  |  |  | spawner | ✓ |  |
| 15 | Stilkin Spawner 8 |  |  |  |  | spawner | ✓ |  |
| 16 | Stilkin Spawner 9 |  |  |  |  | spawner | ✓ |  |
| 17 | Stilkin Spawner 10 |  |  |  |  | spawner | ✓ |  |
| 18 | Stilkin Spawner 11 |  |  |  |  | spawner | ✓ |  |
| 19 | Stilkin Spawner 12 |  |  |  |  | spawner | ✓ |  |
| 20 | Stilkin Trapper Spawner 1 |  |  |  |  | spawner | ✓ |  |
| 21 | Stilkin Trapper Spawner 2 |  |  |  |  | spawner | ✓ |  |
| 22 | Stilkin Trapper Spawner 3 |  |  |  |  | spawner | ✓ |  |
| 23 | Swamp Squit Spawner 1 |  |  |  |  | spawner | ✓ |  |
| 24 | Swamp Squit Spawner 2 |  |  |  |  | spawner | ✓ |  |
| 25 | Swamp Squit Spawner 3 |  |  |  |  | spawner | ✓ |  |
| 26 | Swamp Squit Spawner 4 |  |  |  |  | spawner | ✓ |  |
| 27 | Swamp Squit Spawner 5 |  |  |  |  | spawner | ✓ |  |
| 28 | Swamp Squit Spawner 6 |  |  |  |  | spawner | ✓ |  |
| 29 | Swamp Squit Spawner 7 |  |  |  |  | spawner | ✓ |  |
| 30 | Swamp Squit Spawner 8 |  |  |  |  | spawner | ✓ |  |
| 31 | Swamp Squit Spawner 9 |  |  |  |  | spawner | ✓ |  |
| 32 | Swamp Squit Spawner 10 |  |  |  |  | spawner | ✓ |  |
| 33 | Swamp Squit Spawner 11 |  |  |  |  | spawner | ✓ |  |
| 34 | Swamp Squit Spawner 12 |  |  |  |  | spawner | ✓ |  |
| 35 | muckmaggot 1 | right door | Combat requirements |  | Verified | enemy |  |  |
| 36 | muckmaggot 2 | left door | Combat requirements |  | Verified | enemy |  |  |
| 37 | Fishing Spot 1 — Swamp Bilewater High | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 38 | Fishing Spot 2 — Swamp Bilewater High | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

todo: rewrite this room, enemies required for sharpdart, stalls above water, top floor to mid rightmost drop

## Room Images

### Connections

[![Connections for Bilewater Upper Trap Gauntlet Hall (Shadow_12)](../00-annotations/bilewater/bilewater-upper-trap-gauntlet-hall-connections.png)](../00-annotations/bilewater/bilewater-upper-trap-gauntlet-hall-connections.png)

### Checks

[![Checks for Bilewater Upper Trap Gauntlet Hall (Shadow_12)](../00-annotations/bilewater/bilewater-upper-trap-gauntlet-hall-checks.png)](../00-annotations/bilewater/bilewater-upper-trap-gauntlet-hall-checks.png)

### Scene

[![Scene for Bilewater Upper Trap Gauntlet Hall (Shadow_12)](../00-annotations/bilewater/bilewater-upper-trap-gauntlet-hall-scene.png)](../00-annotations/bilewater/bilewater-upper-trap-gauntlet-hall-scene.png)

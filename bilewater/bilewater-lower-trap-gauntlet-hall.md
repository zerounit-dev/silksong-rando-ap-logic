# Bilewater Lower Trap Gauntlet Hall (Shadow_10)

**Game ID:** Shadow_10

**Contributors:** Herchey, Hutyrix, The Voltwater Vigilante and Leon Sexgod Kennedy

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | bottom | ✓ |
| S2 | right door plat | ✓ |
| S3 | left door plat | ✓ |
| S4 | flea room | ✓ |
| S5 | below flea | ✓ |
| S6 | bottom right | ✓ |
| S7 | up left plat | ✓ |
| S8 | low hall | ✓ |
| S9 | top plat | ✓ |
| S10 | mid top | ✓ |
| S11 | Fishing Spot 1 | ✓ |
| S12 | Fishing Spot 2 | ✓ |
| S13 | Fishing Spot 3 | ✓ |
| S14 | Fishing Spot 4 | ✓ |
| S15 | Fishing Spot 5 | ✓ |
| S16 | Fishing Spot 6 | ✓ |
| S17 | Fishing Spot 7 | ✓ |
| S18 | Fishing Spot 8 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LR | lower right | bottom right | [Bilewater East Bench (Shadow_08)](bilewater-east-bench.md) | C | none |  | Verified | ✓ | breakable wall  Noted as unsafe, 02/12  Pitch black, requires EBK to traverse through. It will be logical someday, but it requires good breakable wall syntax |
| L | left | left door plat | [Bilewater Hanging Corpse Room (Shadow_16)](bilewater-hanging-corpse-room.md) | R | none |  | Verified | ✓ |  |
| R | right | right door plat | [Bilewater Vertical Sac Pogo Room (Shadow_19)](bilewater-vertical-sac-pogo-room.md) | LL | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LM | left to mid | left door plat | up left plat | swim OR run OR clawline right x 1 OR sharpdart OR faydown cloak OR drifter's cloak OR easy beast pogo OR easy voltvessels stall x 1 |  | Verified | ✓ |  |
| LM | left to mid | up left plat | left door plat | swim OR run OR clawline left x 1 OR sharpdart OR faydown cloak OR drifter's cloak OR easy beast pogo |  | Verified | ✓ |  |
| MF | mid to flea | below flea | flea room | cling grip left OR (faydown cloak AND cling grip right) OR scuttlebrace OR (medium flea brew stall 2 AND dash both AND cling grip right) |  | Verified | ✓ |  |
| MF | mid to flea | flea room | below flea | none |  | Verified | ✓ |  |
| MBR | mid to bottom right | below flea | bottom | break wall right |  | Verified | ✓ |  |
| MBR | mid to bottom right | bottom | below flea | cling grip either OR scuttlebrace |  | Verified | ✓ |  |
| WB | wall breakthrough | bottom | bottom right | break wall right AND ((swim OR (proficient movement AND clawline right AND (faydown OR ledge grab right OR cling grip right)))  OR ((hard [hunter,wanderer] voltwater pogo x 2 OR drifters) AND faydown AND cling grip right AND proficient movement)) |  | Verified | ✓ |  |
| WB | wall breakthrough | bottom right | bottom | break wall left AND (swim OR (proficient movement AND faydown AND (clawline left OR sharpdart))) |  | Verified | ✓ |  |
| UL | up to low | up left plat | low hall | (swim OR dash right OR scuttlebrace OR clawline right OR sharpdart OR faydown cloak OR drifter's cloak OR easy voltvessels stall x 1) |  | Verified | ✓ |  |
| UL | up to low | low hall | up left plat | cling grip left OR (faydown cloak AND cling grip right) OR scuttlebrace |  | Verified | ✓ |  |
| LOM | low to mid | low hall | below flea | cling grip right OR (faydown cloak AND cling grip left) OR scuttlebrace OR (cling grip left AND proficient movement) |  | Verified | ✓ |  |
| LOM | low to mid | below flea | low hall | swim OR dash left OR clawline left OR sharpdart OR faydown cloak OR drifter's cloak OR easy beast pogo OR medium [flintslate, voltvessels,flea brew,plasmium] stall OR (proficient movement AND cling grip left) OR medium [hunter,reaper,architect,shaman] pogo OR ((hard damage boost OR ledge grab left ) AND medium witch pogo) OR CBT damage boost |  | Verified | ✓ |  |
| RT | right to top | right door plat | top plat | (silk soar AND (dash left OR clawline left)) OR easy silk soar cancel OR  (faydown cloak AND (cling grip either OR ledge grab left OR easy shaman pogo OR medium [delvers drill,plasmium] stall)) OR easy shaman scuttle slide OR (medium scuttlebrace AND (sharpdart OR clawline left)) OR  (cling grip right AND (clawline left OR sharpdart OR ((cling grip left OR (proficient movement AND ledge grab left)) AND (dash left OR easy beast pogo)))) OR (cling grip left AND rosary pogo) OR medium [hunter,wanderer] voltwater pogo |  | Verified | ✓ | Refined, Dec 14 2026. |
| RT | right to top | top plat | right door plat | none (falling) |  | Verified | ✓ |  |
| FM | flea to mid | below flea | mid top | (faydown AND (cling grip right OR scuttlebrace)) OR  (hard scuttlebrace AND hard pogo off stilkin AND (hard [beast,shaman] pogo OR (hard [hunter,reaper,wanderer,architect,seafarer] pogo AND (clawline right OR sharpdart)))) OR (medium pogo off stilkin AND (clawline right OR sharpdart OR dash right) AND cling grip right) OR (silk soar AND (clawline right OR sharpdart) AND (cling grip right OR medium scuttlebrace)) OR (elite ball knowledge AND hard silk soar cancel AND (faydown OR cling grip right OR easy scuttlebrace OR (clawline right AND ledge grab right) OR (sharpdart AND ledge grab right))) |  | Verified | ✓ | Complete overhaul. Old logic hard required faydown and cling grip right.  ledge grab rights are not required for EBK clawline/sharpdart silk soar cancels, but i can't really do this consistently without them. |
| FM | flea to mid | mid top | below flea | none (falling) |  | Verified | ✓ |  |
| MT | mid to top | mid top | top plat | silk soar OR (faydown AND (cling grip either OR ledge grab right OR easy shaman pogo OR medium [delvers drill,plasmium] stall)) OR (rosary pogo AND cling grip right) |  | Verified | ✓ |  |
| MT | mid to top | top plat | mid top | none (falling) |  | Verified | ✓ |  |
| MR | mid to right | mid top | right door plat | swim OR (clawline right AND (faydown OR drifters OR sharpdart)) OR medium shaman scuttle slide OR (clawline right AND sharpdart) OR medium hunter voltwater pogo 2 OR medium wanderer voltwater pogo 3 OR ((clawline right 2 OR sharpdart 2) AND (ledge grab right OR medium [air bind,thread storm,parry,rune rage,pale nails,flintslate,flea brew,plasmium] stall)) OR (clawline right 2 AND proficient movement) |  | Verified | ✓ |  |
| MR | mid to right | right door plat | mid top | swim OR (clawline left AND (faydown OR drifters  OR sharpdart OR easy beast pogo)) OR ((clawline left x 2 OR sharpdart 2)AND (ledge grab left OR cling grip left OR medium shaman pogo OR medium [air bind,thread storm,parry,rune rage,pale nails,flintslate,flea brew,plasmium] stall)) OR (ledge grab left AND drifters AND (easy shaman pogo OR easy [voltvessels,plasmium,flea brew] stall)) |  | Verified | ✓ |  |
| GF1 | go fish 1 | left door plat | Fishing Spot 8 | none (fishing) |  | Verified | ✓ |  |
| GF2 | go fish 2 | up left plat | Fishing Spot 8 | none (fishing) |  | Verified | ✓ |  |
| GF3 | go fish 3 | low hall | Fishing Spot 4 | none (fishing) |  | Verified | ✓ |  |
| GF4 | go fish 4 | low hall | Fishing Spot 2 | none (fishing) |  | Verified | ✓ |  |
| GF5 | go fish 5 | flea room | Fishing Spot 7 | none (fishing) |  | Verified | ✓ |  |
| GF6 | go fish 6 | below flea | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |
| GF7 | go fish 7 | below flea | Fishing Spot 6 | invalid (fishing) |  | Verified | ✓ | pretty sure you can't fish in this pool |
| GF8 | go fish 8 | bottom right | Fishing Spot 3 | none (fishing) |  | Verified | ✓ |  |
| GF9 | go fish 9 | right door plat | Fishing Spot 5 | none (fishing) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Bilewater - The Flea That Couldn't Make It Past All The Bilewater Traps | flea room | break vines left |  | Verified | collectible | ✓ | Formerly: Flea: Bilehaven |
| 2 | Bilewater - Shell Shard Cache #1 | bottom | attack up AND swim |  | Verified | collectible | ✓ |  |
| 3 | Bilewater - Shell Shard Cache #2 | bottom | attack up AND swim |  | Verified | collectible | ✓ |  |
| 4 | Stilkin 1 | below flea | none |  | Verified | enemy | ✓ |  |
| 5 | Stilkin 2 | top plat | none |  | Verified | enemy | ✓ |  |
| 6 | Stilkin 3 | up left plat | none |  | Verified | enemy | ✓ |  |
| 7 | Stilkin 4 | low hall | none |  | Verified | enemy | ✓ |  |
| 8 | muckmaggot 1 | right door plat | Combat requirements |  | Verified | enemy |  |  |
| 9 | muckmaggot 2 | left door plat | Combat requirements |  | Verified | enemy |  |  |
| 10 | muckmaggot 3 | bottom right | Combat requirements |  | Verified | enemy |  |  |
| 11 | Fishing Spot 1 — Swamp Bilewater High | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 12 | Fishing Spot 2 — Swamp Bilewater High | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 13 | Fishing Spot 3 — Swamp Bilewater High | Fishing Spot 3 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 14 | Fishing Spot 4 — Swamp Bilewater High | Fishing Spot 4 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 15 | Fishing Spot 5 — Swamp Bilewater High | Fishing Spot 5 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 16 | Fishing Spot 6 — Swamp Bilewater High | Fishing Spot 6 | ( go fishing OR go plasmium fishing ) AND invalid |  | Verified | reelbugs | ✓ | pretty sure you can't fish in this pool - hero, 12/25 |
| 17 | Fishing Spot 7 — Swamp Bilewater High | Fishing Spot 7 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 18 | Fishing Spot 8 — Swamp Bilewater High | Fishing Spot 8 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

https://discord.com/channels/731205301247803413/1540758118361727056/1572299374933971146 <-voltwater pogo skip, if you're reading this, feel free to upload this to jane silksong and remove this comment

## Room Images

### Connections

[![Connections for Bilewater Lower Trap Gauntlet Hall (Shadow_10)](../00-annotations/bilewater/bilewater-lower-trap-gauntlet-hall-connections.png)](../00-annotations/bilewater/bilewater-lower-trap-gauntlet-hall-connections.png)

### Checks

[![Checks for Bilewater Lower Trap Gauntlet Hall (Shadow_10)](../00-annotations/bilewater/bilewater-lower-trap-gauntlet-hall-checks.png)](../00-annotations/bilewater/bilewater-lower-trap-gauntlet-hall-checks.png)

### Scene

[![Scene for Bilewater Lower Trap Gauntlet Hall (Shadow_10)](../00-annotations/bilewater/bilewater-lower-trap-gauntlet-hall-scene.png)](../00-annotations/bilewater/bilewater-lower-trap-gauntlet-hall-scene.png)

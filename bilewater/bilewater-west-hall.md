# Bilewater West Hall (Shadow_04b)

**Game ID:** Shadow_04b

**Contributors:** Herchey, Hutyrix and the Tonight Show Band

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | left | ✓ |
| S2 | right | ✓ |
| S3 | mid left | ✓ |
| S4 | mid right | ✓ |
| S5 | Fishing Spot 1 | ✓ |
| S6 | Fishing Spot 2 | ✓ |
| S7 | Fishing Spot 3 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left | left | [Bilewater Organ Entrance (Shadow_04)](bilewater-organ-entrance.md) | UR | none |  | Verified | ✓ |  |
| R | right | right | [Bilewater Lower Bloatroach Tower (Shadow_02)](bilewater-lower-bloatroach-tower.md) | LL | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LML | left to mid left | left | mid left | clawline right OR sharpdart OR dash right OR drifter's cloak OR faydown cloak OR swim OR ((run OR proficient movement) AND easy beast pogo)  OR medium damage boost 2  OR easy [hunter,reaper,beast,witch,architect] pogo OR hard shaman pogo OR easy naked pogo |  | Verified | ✓ | old syntax ignored bile sac pogos  Always possible with damage boost off sac |
| LML | left to mid left | mid left | left | faydown OR drifters OR clawline left OR easy beast pogo OR hard [reaper,shaman] pogo OR sharpdart OR flea brew OR dash left OR ((medium damage boost 2 OR easy naked pogo OR medium hunter pogo) AND (ledge grab left OR cling grip left)) |  | Verified | ✓ |  |
| MLR | mid left to mid right | mid left | mid right | scuttlebrace OR clawline right OR sharpdart OR drifter's cloak OR faydown cloak OR dash right OR swim OR easy [hunter,reaper,beast,architect] pogo OR medium [wanderer,witch,shaman] pogo OR easy naked pogo OR easy damage boost 2 |  | Verified | ✓ | Always possible with bile sac pogos, although sometimes it's not free |
| MLR | mid left to mid right | mid right | mid left | faydown OR  (medium silk soar cancel AND clawline left) OR ((cling grip left OR medium scuttlebrace) AND (clawline left OR sharpdart OR dash left OR drifter's cloak OR flea brew OR medium damage boost 2)) OR (medium [hunter,wanderer] voltwater pogo) |  | Verified | ✓ |  |
| RM | right to mid | mid right | right | faydown cloak OR clawline right OR sharpdart OR drifters OR (easy [hunter, wanderer, witch, architect, shaman] pogo AND (ledge grab right OR cling grip right)) OR (easy [beast, reaper] pogo) OR (medium [hunter,wanderer,witch,shaman] pogo) |  | Verified | ✓ |  |
| RM | right to mid | right | mid right | none |  | Verified | ✓ | Any pogo works here. |
| GF1 | go fish 1 | left | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |
| GF2 | go fish 2 | mid left | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |
| GF3 | go fish 3 | mid right | Fishing Spot 2 | none (fishing) |  | Verified | ✓ |  |
| GF4 | go fish 4 | mid right | Fishing Spot 3 | none (fishing) |  | Verified | ✓ |  |
| GF5 | go fish 5 | right | Fishing Spot 3 | none (fishing) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Swamp Squit 1 | mid right | invalid (first stilkin encounter) |  | Verified | enemy |  | Spawn conditions: metSwampMuckmen=false |
| 2 | Swamp Squit 2 | right | invalid (first stilkin encounter) |  | Verified | enemy |  | Spawn conditions: metSwampMuckmen=false |
| 3 | Stilkin 1 | mid right | invalid (first stilkin encounter) |  | Verified | enemy |  | Spawn conditions: metSwampMuckmen=false |
| 4 | Swamp Squit 3 | mid right | invalid (subsequent stilkin encounters) |  | Verified | enemy |  | Spawn conditions: metSwampMuckmen=true |
| 5 | Swamp Squit 4 | right | invalid (subsequent stilkin encounters) |  | Verified | enemy |  | Spawn conditions: metSwampMuckmen=true |
| 6 | Stilkin 2 | mid right | invalid (subsequent stilkin encounters) |  | Verified | enemy |  | Spawn conditions: metSwampMuckmen=true |
| 7 | Swamp Squit Random Spawn 1 | mid right | none |  | Verified | enemy | ✓ |  |
| 8 | Swamp Squit Random Spawn 2 | mid left | none |  | Verified | enemy | ✓ |  |
| 9 | Swamp Squit Random Spawn 3 | mid right | none |  | Verified | enemy | ✓ |  |
| 10 | Swamp Squit Random Spawn 4 | right | none |  | Verified | enemy | ✓ |  |
| 11 | Stilkin Random Spawn 1 | mid left | none |  | Verified | enemy | ✓ |  |
| 12 | Stilkin Random Spawn 2 | mid right | none |  | Verified | enemy | ✓ |  |
| 13 | muckmaggot 1 | right | Combat requirements |  | Verified | enemy |  |  |
| 14 | muckmaggot 2 | left | Combat requirements |  | Verified | enemy |  |  |
| 15 | Fishing Spot 1 — Swamp Bilewater Low | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 16 | Fishing Spot 2 — Swamp Bilewater Low | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 17 | Fishing Spot 3 — Swamp Bilewater Low | Fishing Spot 3 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Bilewater West Hall (Shadow_04b)](../00-annotations/bilewater/bilewater-west-hall-connections.png)](../00-annotations/bilewater/bilewater-west-hall-connections.png)

### Checks

[![Checks for Bilewater West Hall (Shadow_04b)](../00-annotations/bilewater/bilewater-west-hall-checks.png)](../00-annotations/bilewater/bilewater-west-hall-checks.png)

### Scene

[![Scene for Bilewater West Hall (Shadow_04b)](../00-annotations/bilewater/bilewater-west-hall-scene.png)](../00-annotations/bilewater/bilewater-west-hall-scene.png)

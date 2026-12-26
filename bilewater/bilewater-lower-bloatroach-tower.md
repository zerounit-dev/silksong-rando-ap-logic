# Bilewater Lower Bloatroach Tower (Shadow_02)

**Game ID:** Shadow_02

**Contributors:** Herchey, Wesker (his cat), Pyxl, Hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | low left | ✓ |
| S2 | low right | ✓ |
| S3 | mid right | ✓ |
| S4 | halfway up | ✓ |
| S5 | rosary plat | ✓ |
| S6 | up left | ✓ |
| S7 | first plat up | ✓ |
| S8 | mid climb first | ✓ |
| S9 | halfway plat | ✓ |
| S10 | second plat up | ✓ |
| S11 | halfway right | ✓ |
| S12 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LR | lower right | low right | [Bilewater Lower East Hall (Shadow_03)](bilewater-lower-east-hall.md) | L | none |  | Verified | ✓ |  |
| UR | upper right | halfway right | [Bilewater Upper East Column (Shadow_26)](bilewater-upper-east-column.md) | LL | none |  | Verified | ✓ |  |
| LL | lower left | low left | [Bilewater West Hall (Shadow_04b)](bilewater-west-hall.md) | R | none |  | Verified | ✓ |  |
| MR | middle right | mid right | [Bilewater Shakra Room (Shadow_23)](bilewater-shakra-room.md) | L | none |  | Verified | ✓ |  |
| UL | upper left | up left | [Bilewater Upper West Column (Shadow_14)](bilewater-upper-west-column.md) | LR | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LOW | low left and right | low left | low right | swim OR dash right OR clawline right OR sharpdart OR faydown cloak OR drifter's cloak OR easy beast pogo OR (proficient movement AND run right) |  | Verified | ✓ |  |
| LOW | low left and right | low right | low left | swim OR dash left OR clawline left OR sharpdart OR faydown cloak OR drifter's cloak OR easy beast pogo OR (proficient movement AND run left) |  | Verified | ✓ |  |
| LRM | low right to mid | low right | mid right | easy silk soar cancel AND faydown cloak AND cling grip right |  | Verified | ✓ | Pretty goddamn precise from the silk soar to faydown. Maybe easy_skip though. Very easy to try again without penalty. |
| LRM | low right to mid | mid right | low right | none |  | Verified | ✓ | falling |
| TMC | third small climb | second plat up | mid right | silk soar x 2 OR  (faydown AND (scuttlebrace OR cling grip either)) OR ((cling grip right OR easy scuttlebrace) AND  (sharpdart OR clawline right OR dash right OR drifter's OR flea brew)) OR ((cling grip right OR medium scuttlebrace) AND  (medium damage boost x 2 AND medium [beast,witch,architect] pogo)) OR ((cling grip right OR hard scuttlebrace) AND hard damage boost x 4) |  | Verified | ✓ |  |
| TMC | third small climb | mid right | second plat up | none |  | Verified | ✓ |  |
| MC1 | mid climb 1 | mid right | mid climb first | faydown OR (cling grip left AND (dash left OR drifter's OR faydown OR clawline left OR sharpdart)) OR (medium scuttlebrace AND medium damage boost x 2) |  | Verified | ✓ |  |
| MC1 | mid climb 1 | mid climb first | mid right | none |  | Verified | ✓ | Just needs the sac pogo. |
| MUR | mid to halfway | mid climb first | halfway up | (cling grip right AND faydown AND (intended pogo off bloatroach OR clawline right OR sharpdart OR drifters OR dash right)) OR (cling grip left AND faydown AND scuttlebrace AND (clawline left OR sharpdart)) OR (cling grip both AND (clawline both OR (clawline right AND drifter's cloak) OR (proficient movement AND dash both))) OR hard shaman scuttle slide |  | Verified | ✓ | brick |
| MUR | mid to halfway | halfway up | mid climb first | none |  | Verified | ✓ | falling |
| UPR | halfway to rosary | halfway plat | rosary plat | faydown cloak OR (cling grip left AND intended enemy pogo off bloatroach AND (clawline right OR sharpdart OR drifter's cloak OR easy beast pogo)) OR Silk Soar OR (medium [hunter,reaper, wanderer,beast] pogo AND drifters AND cling grip right) OR (medium shaman pogo AND (ledge grab right OR cling grip right)) OR (silk soar AND (drifters OR dash right OR clawline right OR faydown OR sharpdart)) OR (medium pogo off bloatroach AND cling grip left AND clawline right) OR medium shaman scuttle slide |  | Verified | ✓ |  |
| UPR | halfway to rosary | rosary plat | halfway plat | none |  | Verified | ✓ | falling |
| HUL | halfway to upper left | halfway plat | up left | (faydown cloak AND (cling grip both OR (cling grip left AND scuttlebrace AND proficient movement))) OR (medium shaman pogo AND cling grip both AND (drifters OR ((clawline right x 2 OR sharpdart 2 OR dash right) AND (intended enemy pogo off bloatroach OR clawline left OR sharpdart OR dash left)))) OR (hard shaman pogo AND cling grip both AND (clawline left OR drifters OR sharpdart OR intended enemy pogo off bloatroach))  OR (silk soar AND (drifters OR clawline left OR sharpdart)) OR (easy silk soar cancel AND easy [air bind, thread storm, parry, rune rage, pale nails, plasmium, voltvessels, flintslate, flea brew] stall AND cling grip left) OR (medium silk soar cancel AND silkhearts x 1 AND cling grip left) |  | Verified | ✓ |  |
| HUL | halfway to upper left | up left | halfway plat | none |  | Verified | ✓ | falling |
| LSC | low to second plat | low left | second plat up | (silk soar AND (faydown OR drifters OR clawline right OR sharpdart OR easy beast pogo)) OR (easy silk soar cancel AND (dash right OR easy flea brew stall x 2 OR easy plasmium stall x 3)) |  | Verified | ✓ | logic only for silk soar (can't soar on first plat up) |
| FSC | first small climb | low left | first plat up | Silk soar OR  (faydown cloak AND (cling grip right OR scuttlebrace OR (cling grip left AND hard beast bind stall))) OR  (medium [hunter, wanderer] voltwater pogo AND faydown AND cling grip left) OR  (medium [hunter, wanderer] voltwater pogo  AND (hard scuttlebrace OR cling grip right)) |  | Verified | ✓ | Honorable contributor mention: Vendryth saved 0.6.0 bilewater syntax less than a day before release  ty pilky  np  Forgor about soar, although SSC exists, it doesn't hurt to label it here2 |
| SSC | second small climb | first plat up | second plat up | (faydown AND (cling grip left OR dash right OR clawline right OR sharpdart OR drifters OR  easy beast pogo))   OR (cling grip left AND (clawline right x 1 OR sharpdart x 1 OR dash right OR easy beast pogo OR medium [flea brew,plasmium,voltvessels] stall x 2 OR hard [parry,pale nails] stall x 3))  OR (cling grip right AND clawline right x 1 AND medium pogo off miremite (use clawline on enemy when it is as far to the left as possible)) OR hard shaman scuttle slide  OR (elite ball knowledge  AND faydown AND (easy delvers drill stall OR (needolin AND (bind OR CBT damage boost (use needolin on ledge, bonk your head on the ceiling, jump right and pray you won't get hit, only TAS can make it first try without taking damage, better setup has to be discovered))))) |  | Verified | ✓ | I won't incude frame perfect thorn jumps in syntax as long as i can't do them consistently 11/23/26 -Hutyrix  I will include this jump only if someone has capability to bind, to make it a little easier, other than that, EBK is ruthless... ..unless you find drill. 12/03/26 -Hutyrix |
| LSC | low to second plat | second plat up | low left | faydown OR drifters OR run left OR clawline left OR easy [air bind, thread storm, parry, rune rage, pale nails, plasmium, voltvessels, flintslate, flea brew] stall OR flea brew OR easy [hunter, reaper, beast, witch, architect, shaman] pogo OR easy wanderer charge OR sharpdart OR easy naked pogo OR (elite ball knowledge AND medium delvers drill stall (drill leftmost thorns))  OR swim |  | Verified | ✓ | Almost free.  SSC & FSC are one-ways because how useless harder syntax would be |
| SSL | silk soar left | second plat up | halfway up | silk soar |  | Verified | ✓ |  |
| SSL | silk soar left | halfway up | second plat up | none |  | Verified | ✓ |  |
| HP | halfway platting | halfway up | halfway plat | silk soar OR (cling grip left AND faydown) OR  (easy shaman pogo AND faydown AND (drifter's OR clawline left)) OR (faydown AND clawline left AND (ledge grab left OR easy pogo off miremite)) |  | Verified | ✓ |  |
| HP | halfway platting | halfway plat | halfway up | none |  | Verified | ✓ |  |
| RPT | rosary plat to top | rosary plat | up left | (faydown AND intended pogo off bloatroach AND cling grip right)   OR ((easy shaman pogo OR hard reaper pogo ) AND cling grip both AND dash left AND clawline left 2 AND (dash right OR clawline right OR sharpdart)) OR (hard shaman pogo AND faydown AND drifters AND dash left) OR hard shaman scuttle slide |  | Verified | ✓ | Due to the nature of the room, enemy pogos are expected here.  (w/o damage tanks, pogo bile sac while it explodes) |
| RPT | rosary plat to top | up left | rosary plat | clawline right OR sharpdart OR drifter's OR faydown OR dash right |  | Verified | ✓ |  |
| HUR | halfway up to right | halfway up | halfway right | faydown cloak OR drifter's cloak OR clawline right x 3 OR dash right OR easy beast pogo OR (run right AND easy architect pogo) |  | Verified | ✓ |  |
| HUR | halfway up to right | halfway right | halfway up | faydown cloak OR drifter's cloak OR clawline left x 3 OR dash left OR easy [beast,architect] pogo |  | Verified | ✓ |  |
| HRP | halfway right to plat | halfway right | halfway plat | (clawline left 3 AND (cling grip left OR medium scuttlebrace)) OR medium shaman scuttle slide |  | Verified | ✓ | syntax intentionally doesn't include ways that can be reached by HUR - Hutyrix 12/4 |
| HRP | halfway right to plat | halfway plat | halfway right | medium reaper pogo AND medium damage boost 2 |  | Verified | ✓ | syntax intentionally doesn't include ways that can be reached by HUR & HP - Hutyrix 12/4 |
| SSR | silk soar right | halfway right | mid right | none (non-crest-dependent bile sac pogoing) |  | Verified | ✓ |  |
| SSR | silk soar right | mid right | halfway right | easy silk soar cancel AND ((easy damage boost 2 AND (ledge grab right OR cling grip right)) OR easy beast pogo OR medium [hunter,reaper] pogo OR dash right OR clawline right OR drifters OR faydown OR sharpdart) |  | Verified | ✓ |  |
| GF1 | go fish 1 | low left | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |
| GF2 | go fish 2 | low right | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Bilewater - Rosaries Guarded By A Bloatroach In The Lower Tower | rosary plat | none |  | Verified | collectible | ✓ | Formerly: Bilewater - Frayed Rosary String |
| 2 | Bloatroach 1 | rosary plat | none |  | Verified | enemy | ✓ |  |
| 3 | Bloatroach 2 | up left | none |  | Verified | enemy | ✓ |  |
| 4 | Bloatroach 3 | halfway up | none |  | Verified | enemy | ✓ |  |
| 5 | Bloatroach 4 | halfway up | none |  | Verified | enemy | ✓ |  |
| 6 | Miremite 1 | halfway plat | none |  | Verified | enemy | ✓ |  |
| 7 | Miremite 2 | mid right | none |  | Verified | enemy | ✓ |  |
| 8 | Miremite 3 | second plat up | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 9 | muckmaggot 1 | low left | Combat requirements |  | Verified | enemy |  |  |
| 10 | muckmaggot 2 | low right | Combat requirements |  | Verified | enemy |  |  |
| 11 | Fishing Spot 1 — Swamp Bilewater Low | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Bilewater Lower Bloatroach Tower (Shadow_02)](../00-annotations/bilewater/bilewater-lower-bloatroach-tower-connections.png)](../00-annotations/bilewater/bilewater-lower-bloatroach-tower-connections.png)

### Checks

[![Checks for Bilewater Lower Bloatroach Tower (Shadow_02)](../00-annotations/bilewater/bilewater-lower-bloatroach-tower-checks.png)](../00-annotations/bilewater/bilewater-lower-bloatroach-tower-checks.png)

### Scene

[![Scene for Bilewater Lower Bloatroach Tower (Shadow_02)](../00-annotations/bilewater/bilewater-lower-bloatroach-tower-scene.png)](../00-annotations/bilewater/bilewater-lower-bloatroach-tower-scene.png)

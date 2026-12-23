# Clambite Cove (Bay_Island_Clam)

**Game ID:** Bay_Island_Clam

**Contributors:** Pilky

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | left shore | ✓ |
| S2 | right shore | ✓ |
| S3 | lower pearl cave | ✓ |
| S4 | upper pearl cave | ✓ |
| S5 | shell shards | ✓ |
| S6 | viewing platform | ✓ |
| S7 | first ledge | ✓ |
| S8 | lower cliffs | ✓ |
| S9 | platform above shore | ✓ |
| S10 | mid low cliffs left | ✓ |
| S11 | mid low cliffs right | ✓ |
| S12 | mid up cliffs | ✓ |
| S13 | upper cliffs left | ✓ |
| S14 | upper cliffs right | ✓ |
| S15 | right shore up 1 | ✓ |
| S16 | right shore up 2 | ✓ |
| S17 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUB | bot_sub | left shore | [Seaswimmer Menu (Bay_Submersible)](../fast-travel/seaswimmer-menu.md) | CC | none |  | Verified | ✓ | represents both boatbug and submarine |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| G1 | gust 1 | left shore | first ledge | silk soar OR (drifters AND soul of gust clam AND (easy scuttlebrace OR faydown OR cling grip left OR ledge grab left OR proficient movement))  OR (faydown AND easy pogo off gust clam AND (easy [shaman,beast,reaper] pogo OR cbt seafarer pogo)) |  | Verified | ✓ |  |
| G1 | gust 1 | first ledge | left shore | none |  | Verified | ✓ |  |
| G2 | gust 2 | first ledge | platform above shore | (easy silk soar cancel AND proficient movement) OR (drifters AND soul of gust clam) OR (faydown AND spike pogo AND (clawline left OR easy beast pogo OR ((dash left OR sprint left OR sharpdart OR drifters) AND easy [shaman,reaper] pogo) OR (sprint left AND (medium [architect,wanderer] pogo OR hard [witch] pogo)))) |  | Verified | ✓ |  |
| G2 | gust 2 | platform above shore | first ledge | faydown OR drifters OR dash right OR sprint right OR easy [shaman,beast,hunter,architect,seafarer,reaper,witch] pogo OR cling grip right OR ledge grab right OR easy bind stall OR easy [voltvessels,flintslate,plasmium,flea brew,pale nails,parry,thread storm,rune rage,silkspear,delvers drill,silkshot original] stall OR flea brew OR sharpdart OR easy [beast,wanderer,seafarer,reaper] charge |  | Verified | ✓ | literally anything that give 1 nanometer of extra distance |
| G3 | gust 3 | platform above shore | mid low cliffs left | (drifters AND soul of gust clam) OR (proficient movement AND spike pogo AND clawline right x 3 AND (cling grip right OR ledge grab right OR medium scuttlebrace OR easy [hunter,reaper,beast,shaman,architect,witch] pogo OR medium seafarer pogo)) OR (spike pogo AND faydown AND (easy [shaman,reaper] pogo OR medium beast pogo OR clawline right)) |  | Verified | ✓ |  |
| G3 | gust 3 | mid low cliffs left | platform above shore | drifters OR faydown OR clawline right OR sharpdart OR easy [beast,hunter,architect] pogo OR dash right |  | Verified | ✓ |  |
| FS | floor shortcut | lower cliffs | first ledge | clear collapsing floor above first clam |  | Verified | ✓ |  |
| FS | floor shortcut | first ledge | lower cliffs | (clear collapsing floor above first clam AND (medium silk soar cancel OR (faydown AND (ledge grab right OR cling grip right OR medium shaman pogo OR (medium beast bind stall AND easy beast pogo))))) |  | Verified | ✓ |  |
| CW | mid low clam wall | mid low cliffs left | mid low cliffs right | break wall right |  |  | ✓ |  |
| CW | mid low clam wall | mid low cliffs right | mid low cliffs left | break wall left |  |  | ✓ |  |
| OFL | over first ledge | platform above shore | lower cliffs | spike pogo AND (faydown OR drifters OR easy beast pogo OR sprint right OR dash right OR clawline right OR sharpdart) |  | Verified | ✓ |  |
| OFL | over first ledge | lower cliffs | platform above shore | spike pogo AND (medium beast pogo OR drifters OR faydown OR clawline left OR sharpdart) |  | Verified | ✓ |  |
| SPC | shore pearl cave | lower pearl cave | right shore | none |  | Verified | ✓ |  |
| SPC | shore pearl cave | right shore | lower pearl cave | break wall left AND (easy silk soar cancel OR (faydown AND ((easy shaman pogo AND medium enemy pogo off clambeast) OR ((cling grip left OR ledge grab left) AND ((easy enemy pogo off clambeast AND easy shaman pogo) OR (medium enemy pogo off clambeast)))))) |  | Verified | ✓ |  |
| U1 | up 1 | right shore | right shore up 1 | cling grip left  OR (faydown AND (ledge grab left OR easy pogo off clambeast OR medium beast reserve bind stall OR (medium shaman pogo AND medium [pale nails,thread storm,parry,rune rage] stall))) OR (easy scuttlebrace AND (easy pogo off clambeast OR faydown OR easy shaman pogo OR medium beast bind stall)) OR silk soar | TODO | Verified | ✓ |  |
| U1 | up 1 | right shore up 1 | right shore | none |  | Verified | ✓ |  |
| U2 | up 2 | right shore up 1 | right shore up 2 | silk soar OR cling grip either OR easy scuttlebrace  OR (faydown AND (ledge grab right OR medium bind stall OR easy beast bind stall OR easy shaman pogo OR medium beast charge OR easy pogo off clambeast OR easy [voltvessels,plasmium,flea brew] stall)) |  | Verified | ✓ |  |
| U2 | up 2 | right shore up 2 | right shore up 1 | none |  | Verified | ✓ |  |
| U3 | up 3 | right shore up 2 | lower cliffs | silk soar OR (drifters AND soul of gust clam) OR (faydown AND easy enemy pogo off gust clam AND (ledge grab right OR cling grip right) AND (easy shaman pogo OR (medium [reaper,seafarer] pogo AND medium reserve bind stall) OR (easy beast pogo AND easy beast reserve bind stall))) |  | Verified | ✓ |  |
| U3 | up 3 | lower cliffs | right shore up 2 | none |  | Verified | ✓ |  |
| UCG | upper cliffs gap | upper cliffs right | upper cliffs left | faydown OR cling grip left OR ledge grab left OR easy scuttlebrace OR dash left OR sprint left OR clawline left OR sharpdart OR drifters OR easy [plasmium,voltvessels] stall OR flea brew OR easy [beast,shaman] pogo OR easy [beast,architect,wanderer] charge OR medium seafarer pogo  OR (easy enemy pogo off clambeast AND (easy [reaper,architect,seafarer,hunter] pogo)) |  | Verified | ✓ |  |
| UCG | upper cliffs gap | upper cliffs left | upper cliffs right | none |  | Verified | ✓ |  |
| TP | telescope platforming | upper cliffs left | viewing platform | (hard shaman pogo AND easy pogo off heavy groll) OR faydown OR medium silk soar cancel OR (easy silk soar cancel AND (ledge grab either OR cling grip either)) OR (silk soar AND easy enemy pogo off heavy groll) |  | Verified | ✓ |  |
| TP | telescope platforming | viewing platform | upper cliffs left | none |  | Verified | ✓ |  |
| UG | upper gust | mid up cliffs | upper pearl cave | drifters AND break wall right |  | Verified | ✓ |  |
| UG | upper gust | upper pearl cave | mid up cliffs | none |  | Verified | ✓ |  |
| UP | upper spike pogo | upper pearl cave | shell shards | spike pogo AND (faydown OR clawline right OR easy [reaper,shaman,beast] pogo OR medium [architect] pogo OR hard [seafarer] pogo OR (hard wanderer pogo AND wanderer longclaw down)) |  | Verified | ✓ |  |
| UP | upper spike pogo | shell shards | upper pearl cave | spike pogo AND break wall right |  | Verified | ✓ |  |
| LCD | low cliffs drop | mid low cliffs right | lower cliffs | none |  | Verified | ✓ |  |
| LCD | low cliffs drop | lower cliffs | mid low cliffs right | spike pogo AND ((drifters AND soul of gust clam) OR (faydown AND easy shaman pogo AND easy enemy pogo off gust clam AND (cling grip left OR ledge grab left))) |  | Verified | ✓ |  |
| CPC | cliff pearl cave | lower cliffs | lower pearl cave | break wall left |  | Verified | ✓ |  |
| CPC | cliff pearl cave | lower pearl cave | lower cliffs | cling grip left OR (easy scuttlebrace AND (faydown OR easy shaman pogo)) |  | Verified | ✓ |  |
| MCD | mid cliffs drop | mid up cliffs | mid low cliffs right | none |  | Verified | ✓ |  |
| MCD | mid cliffs drop | mid low cliffs right | mid up cliffs | drifters AND soul of gust clam AND faydown AND (clawline left) |  | Verified | ✓ |  |
| UCD | up cliffs drop | upper cliffs right | mid up cliffs | none |  | Verified | ✓ |  |
| UCD | up cliffs drop | mid up cliffs | upper cliffs right | spike pogo AND drifters AND soul of gust clam AND (faydown OR cling grip left OR ledge grab left OR easy scuttlebrace) |  | Verified | ✓ |  |
| BS | big soar | left shore | upper cliffs left | ((medium silk soar cancel AND faydown) OR (easy silk soar cancel AND faydown AND (ledge grab right OR cling grip right)) OR (silk soar AND cling grip right AND faydown)) |  |  | ✓ | need to soar off edge of Sub  OR just Silk Soar if travelling with Boatbug |
| BS | big soar | upper cliffs left | left shore | none |  | Verified | ✓ |  |
| SRS | small right soar | right shore | lower cliffs | silk soar |  | Verified | ✓ |  |
| SRS | small right soar | lower cliffs | right shore | none |  | Verified | ✓ |  |
| BRS | big right soar | lower cliffs | shell shards | easy silk soar cancel |  | Verified | ✓ |  |
| BRS | big right soar | shell shards | lower cliffs | none |  | Verified | ✓ |  |
| UHC | upper high cross | viewing platform | shell shards | clawline right x 6 OR (drifters AND spike pogo) OR (medium hunter pogo AND (medium voltvessels stall x 6 OR medium silkshot original stall x 8)) OR (hard architect pogo AND (medium voltvessels stall x 4 OR hard silkshot original stall x 6)) OR easy scuttleglide |  | Verified | ✓ |  |
| ULC | upper low cross | upper cliffs right | shell shards | easy scuttleglide OR clawline right x 4 OR (sprint right AND dash right AND faydown AND drifters) | TODO |  | ✓ |  |
| ULC | upper low cross | shell shards | upper cliffs right | easy scuttleglide | TODO |  | ✓ |  |
| MCC | mid cliff climb | mid low cliffs left | mid up cliffs | silk soar OR (drifters AND soul of  gust clam) |  | Verified | ✓ |  |
| YAS | yet another soar | mid low cliffs left | upper cliffs right | easy silk soar cancel AND (medium shaman pogo OR (faydown AND (clawline left OR easy [shaman,beast,reaper,architect] pogo OR medium [wanderer,hunter,witch] pogo))) |  | Verified | ✓ |  |
| YAS | yet another soar | upper cliffs right | mid low cliffs left | none |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | RestBench_Boat | left shore |  |  |  | bench | ✓ | travelling with Boatbug - only before acquiring Sea Swimmer |
| 2 | Clambite Cove - Squib Jig | right shore | none |  |  | collectible | ✓ |  |
| 3 | Clambite Cove - Shell Shard Cache #1 | shell shards | none |  |  | resource | ✓ |  |
| 4 | Clambite Cove - Shell Shard Cache #2 | shell shards | none |  |  | resource | ✓ |  |
| 5 | Clambite Cove - Shell Shard Cache #3 | shell shards | none |  |  | resource | ✓ |  |
| 6 | Clambite Cove - Lower Pearl Cache | lower pearl cave | none |  |  | resource | ✓ |  |
| 7 | Clambite Cove - Upper Pearl Cache | upper pearl cave | none |  |  | resource | ✓ |  |
| 8 | collapsing floor above first clam | lower cliffs | none |  |  | blockade | ✓ |  |
| 9 | Use Clambite Cove Telescope | viewing platform | None |  | Verified | event | ✓ | unlocks gamorga island |
| 10 | Clambeast 1 | upper pearl cave | none |  |  | enemy | ✓ |  |
| 11 | Clambeast 2 | lower cliffs | none |  |  | enemy | ✓ |  |
| 12 | Clambeast 3 | right shore up 1 | none |  |  | enemy | ✓ |  |
| 13 | Clambeast 4 | upper cliffs right | none |  |  | enemy | ✓ |  |
| 14 | Clambeast 5 | right shore | break wall left |  |  | enemy | ✓ |  |
| 15 | Squib 1 | right shore | none |  |  | enemy | ✓ |  |
| 16 | Heavy Groll 1 | viewing platform | none |  |  | enemy | ✓ |  |
| 17 | Squib 2 | right shore | none |  |  | enemy | ✓ |  |
| 18 | Gust Clam 1 | mid low cliffs left | none |  |  | enemy | ✓ |  |
| 19 | Gust Clam 2 | right shore up 2 | none |  |  | enemy | ✓ |  |
| 20 | Gust Clam 3 | lower cliffs |  |  |  | enemy | ✓ |  |
| 21 | Gust Clam 4 | mid low cliffs left | spike pogo AND (drifters OR cling grip left) |  |  | enemy | ✓ |  |
| 22 | Gust Clam 5 | platform above shore | none |  |  | enemy | ✓ |  |
| 23 | Gust Clam 6 | mid up cliffs | spike pogo |  |  | enemy | ✓ |  |
| 24 | Gust Clam 7 | lower cliffs | spike pogo |  |  | enemy | ✓ |  |
| 25 | Gust Clam 8 | mid up cliffs | none |  |  | enemy | ✓ |  |
| 26 | Gust Clam 9 | left shore | none |  |  | enemy | ✓ |  |
| 27 | Groll 1 |  |  |  |  | enemy | ✓ | I think these are summoned by the Heavy Groll? |
| 28 | Groll 2 |  |  |  |  | enemy | ✓ | " |
| 29 | Groll 3 |  |  |  |  | enemy | ✓ | " |
| 30 | Gust Clam 10 | first ledge | none |  |  | enemy | ✓ |  |
| 31 | Fishing Spot 1 — Bay Clam | Fishing Spot 1 | go fishing OR go plasmium fishing |  |  | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Clambite Cove (Bay_Island_Clam)](../00-annotations/undersea/clambite-cove-connections.png)](../00-annotations/undersea/clambite-cove-connections.png)

### Checks

[![Checks for Clambite Cove (Bay_Island_Clam)](../00-annotations/undersea/clambite-cove-checks.png)](../00-annotations/undersea/clambite-cove-checks.png)

### Scene

[![Scene for Clambite Cove (Bay_Island_Clam)](../00-annotations/undersea/clambite-cove-scene.png)](../00-annotations/undersea/clambite-cove-scene.png)

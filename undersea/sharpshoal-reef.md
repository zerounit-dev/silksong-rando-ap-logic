# Sharpshoal Reef (Bay_Island_Test)

**Game ID:** Bay_Island_Test

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Submarine | ✓ |
| S2 | The first squib | ✓ |
| S3 | Top of the landward isle | ✓ |
| S4 | Bell 1 | ✓ |
| S5 | Some saltspores | ✓ |
| S6 | Bottom of the steps | ✓ |
| S7 | Coral island 1 | ✓ |
| S8 | Squibiest jiggiest | ✓ |
| S9 | Coral island 2 | ✓ |
| S10 | Bell 2 | ✓ |
| S11 | Crustiest nut | ✓ |
| S12 | Middle nut | ✓ |
| S13 | Right Nut | ✓ |
| S14 | Shard Bundle Nut | ✓ |
| S15 | Coral island 3 | ✓ |
| S16 | Coral island 4 | ✓ |
| S17 | Hornet learns to read | ✓ |
| S18 | Bell 3 | ✓ |
| S19 | Seagul reef | ✓ |
| S20 | Halfway up the spikes | ✓ |
| S21 | Fishing Spot 1 | ✓ |
| S22 | Fishing Spot 2 | ✓ |
| S23 | Fishing Spot 3 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SUB | bot_sub | Submarine | [Seaswimmer Menu (Bay_Submersible)](../fast-travel/seaswimmer-menu.md) | SR | none |  | Verified | ✓ | represents both boatbug and submarine |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TW | Tall wall | Submarine | The first squib | ( silk soar  AND ( cling grip right OR ledge grab right OR faydown cloak OR Easy scuttlebrace ) ) OR ( Hard scuttlebrace AND clawline left AND faydown cloak ) OR ( Cling grip right AND ( Faydown cloak OR Medium Flea Brew Stall OR Rosary Cannon Pogo OR   (Elite Ball Knowledge AND CBT damage boost off squib AND cling grip right AND Easy [Curveclaw,Pimpillo,Cogfly] use ) ) ) |  | Verified | ✓ | probably some bullshit stall logic to avoid faydown here  exactly. grogo is easier than heal/rune stall 0_0 I'm not adding those lol  FIRST COGFLY SKIP IN SYNTAX HOLY DISCOVERY (easier than rune stall) |
| TW | Tall wall | The first squib | Submarine | None |  | Verified | ✓ |  |
| LI | Landward Isle | The first squib | Top of the landward isle | cling grip right OR easy silk soar cancel OR ( faydown cloak AND ledge grab right AND ( easy pale nails stall x 1 OR easy thread storm stall x 1 OR easy rune rage stall x 1 OR easy flea brew stall x 1 ) ) |  | Verified | ✓ |  |
| LI | Landward Isle | Top of the landward isle | The first squib | None |  | Verified | ✓ |  |
| B1 | Bell 1 | Top of the landward isle | Bell 1 | easy silk soar cancel OR faydown cloak OR ( intended [hunter,wanderer,reaper,architect,shaman,witch,seafarer] pogo AND ( Ledge grab right OR cling grip right ) AND ( Dash left OR clawline left OR sprint left OR sharpdart ) ) |  | Verified |  |  |
| B1 | Bell 1 | Bell 1 | Top of the landward isle | None |  | Verified |  |  |
| S1 | Step 1 | Top of the landward isle | Some saltspores | None |  | Verified | ✓ |  |
| S1 | Step 1 | Some saltspores | Top of the landward isle | Ledge grab left OR cling grip either OR scuttlebrace OR faydown cloak OR ( easy damage boost off saltspore x 1 AND easy drill crystal pogo AND ( easy delvers drill stall OR ledge grab left ) ) |  | Verified | ✓ |  |
| S2 | Step 2 | Some saltspores | Bottom of the steps | None |  | Verified | ✓ |  |
| S2 | Step 2 | Bottom of the steps | Some saltspores | Cling grip left OR ledge grab left OR scuttlebrace OR faydown cloak OR easy delvers drill stall OR easy seafarer pogo OR easy shaman pogo OR easy beast charge OR easy plasmium stall OR easy voltvessels stall x 1 OR easy beast crest heal stall |  | Verified | ✓ |  |
| FLY | I believe i can fly | Bell 1 | Bell 3 | Clawline right x 14 AND drifters cloak AND ( easy shaman pogo OR faydown cloak OR easy pogo off heavy groll OR easy wanderer pogo OR easy seafarer pogo OR easy reaper pogo ) |  | Verified | ✓ |  |
| SQ1 | Squibing it | Bottom of the steps | Squibiest jiggiest | ( Swim AND ( ledge grab left OR cling grip left OR faydown cloak OR easy damage boost off saltspore OR easy pogo Off saltspore OR easy [hunter,wanderer] voltvessels water pogo OR easy [seafarer,shaman] pogo OR easy delver's drill stall ) ) OR ( hard damage boost off saltspore 2 AND hard shaman pogo AND drifters AND clawline left 2 AND ( ledge grab left OR cling grip left ) ) |  | Verified | ✓ | Cant really test more methods here cause cant despawn saltspores who just force you up  Added some of them |
| SQ2 | Jigging it | Coral island 1 | Squibiest jiggiest | ( Swim AND ( ledge grab left OR cling grip left OR faydown cloak OR easy damage boost off saltspore OR easy pogo Off saltspore OR easy [hunter,wanderer,seafarer] voltvessels water pogo ) ) OR ( hard damage boost off saltspore 2 AND hard shaman pogo AND drifters AND clawline left 2 AND ( ledge grab left OR cling grip left ) ) |  | Verified | ✓ |  |
| SQ2 | Jigging it | Squibiest jiggiest | Coral island 1 | swim AND ( cling grip right OR ( Faydown cloak AND Ledge grab right ) OR scuttlebrace ) |  | Verified | ✓ |  |
| SQ1 | Squibing it | Squibiest jiggiest | Bottom of the steps | Swim AND hard shaman pogo AND medium pogo off saltspore |  | Verified | ✓ |  |
| C1 | Coral 1 | Bottom of the steps | Coral island 1 | sprint right OR dash right OR ( swim AND cling grip right ) OR clawline right OR faydown cloak OR drifters cloak OR sharpdart |  | Verified | ✓ |  |
| C1 | Coral 1 | Coral island 1 | Bottom of the steps | ( Faydown AND ( Drifters cloak OR clawline left OR sprint left OR dash left OR sharpdart ) ) OR ( cling grip left AND ( Clawline left OR ( Faydown cloak AND easy pogo off saltspore ) OR drifters cloak ) ) |  | Verified | ✓ |  |
| C2 | Coral 2 | Coral island 1 | Coral island 2 | None |  | Verified | ✓ |  |
| C2 | Coral 2 | Coral island 2 | Coral island 1 | ledge grab either OR cling grip either OR faydown cloak OR easy silk soar cancel OR sprint left OR dash left OR clawline left OR sharpdart OR drifters cloak OR medium cross stitch stall x 3 OR easy beast pogo OR easy voltvessels stall x 1 OR easy plasmium stall x 2 |  | Verified | ✓ |  |
| C3 | Coral 3 | Coral island 2 | Crustiest nut | clawline right OR sharpdart OR ( sprint right AND ( Dash right OR faydown cloak OR drifters cloak OR ( medium air bind stall AND ( medium hunter pogo OR easy architect pogo ) ) OR ( ( medium wanderer charge OR easy reaper charge ) AND medium air bind stall AND ledge grab right ) OR easy beast pogo OR easy seafarer charge ) ) OR ( Faydown cloak AND ( Drifters cloak OR dash right ) ) |  |  | ✓ | definately a tonne more combos for this one will back to it after christmas |
| C3 | Coral 3 | Crustiest nut | Coral island 2 | None |  |  | ✓ |  |
| F1 | Fishin | Submarine | Fishing Spot 1 | None |  | Verified |  |  |
| F2 | Fishin 2 | Squibiest jiggiest | Fishing Spot 2 | None |  | Verified |  |  |
| F3 | Fishin 3 | Coral island 1 | Fishing Spot 2 | None |  | Verified |  |  |
| F4 | Fishin 4 | Coral island 2 | Fishing Spot 2 | None |  | Verified |  |  |
| F5 | Fishin 5 | Crustiest nut | Fishing Spot 2 | None |  | Verified |  |  |
| F6 | Fishin  6 | Coral island 3 | Fishing Spot 2 | None |  | Verified |  |  |
| F7 | Fishin 7 | Coral island 4 | Fishing Spot 2 | None |  | Verified |  |  |
| F8 | Fishin 8 | Hornet learns to read | Fishing Spot 2 | None |  | Verified |  |  |
| F9 | Fishin 9 | Bottom of the steps | Fishing Spot 2 | None |  | Verified |  |  |
| F10 | Fishin 10 | Seagul reef | Fishing Spot 3 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Brig Key | Seagul reef |  |  | Verified | collectible | ✓ |  |
| 2 | Sharpshoal Reef Shard Bundle | Shard Bundle Nut | None |  | Verified | collectible | ✓ |  |
| 3 | Sharpshoal reef squib jig | Squibiest jiggiest | None |  | Verified | collectible | ✓ |  |
| 4 | Sub Bench | Submarine | None |  | Verified | bench | ✓ |  |
| 5 | Use Sharpshoal Reef Telescope | Seagul reef | prereq Bell 1 AND prereq Bell 2 AND prereq Bell 3 AND prereq Bell 4 AND ( elite ball knowledge OR prereq puzzle instructions ) |  | Verified | event | ✓ | discovers scourer's fort |
| 6 | Puzzle instructions | Hornet learns to read | None |  | Verified | lore | ✓ |  |
| 7 | Bell 1 | Bell 1 | None |  | Verified | event | ✓ |  |
| 8 | Bell 2 | Bell 2 | None |  | Verified | event | ✓ |  |
| 9 | Bell 3 | Bell 3 | None |  | Verified | event | ✓ |  |
| 10 | Bell 4 | Seagul reef | None |  | Verified | event | ✓ |  |
| 11 | Groll 1 | Seagul reef |  |  |  | enemy | ✓ |  |
| 12 | Groll 2 | Seagul reef |  |  |  | enemy | ✓ |  |
| 13 | Groll 3 | Seagul reef |  |  |  | enemy | ✓ |  |
| 14 | Scourer Cannoneer 1 | Seagul reef |  |  |  | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 15 | Scourer Rigfly 1 | Seagul reef |  |  |  | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 16 | Scourer Breacher 1 | Seagul reef |  |  |  | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 17 | Scourer Breacher 2 | Seagul reef |  |  |  | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 18 | Scourer Breacher 3 | Seagul reef |  |  |  | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 19 | Scourer Pinchclaw 1 | Seagul reef |  |  |  | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 20 | Scourer Pinchclaw 2 | Seagul reef |  |  |  | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 21 | Scourer Rigfly 2 | Seagul reef |  |  |  | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 22 | Scourer Rigfly 3 | Seagul reef |  |  |  | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 23 | Scourer Cannoneer 2 | Seagul reef |  |  |  | enemy | ✓ | Spawn conditions: upgradedSeafarerCrest=true, bayHugeGullChasedFromTavern=true |
| 24 | Harpoon Hermit 1 | Coral island 4 |  |  |  | enemy | ✓ |  |
| 25 | Winged Hermit 1 | Bell 2 |  |  |  | enemy | ✓ |  |
| 26 | Harpoon Hermit 2 | Coral island 1 |  |  |  | enemy | ✓ |  |
| 27 | Heavy Groll 1 | Bell 3 |  |  |  | enemy | ✓ |  |
| 28 | Hook Hermit 1 | Coral island 4 |  |  |  | enemy | ✓ |  |
| 29 | Winged Hermit 2 | Coral island 3 |  |  |  | enemy | ✓ |  |
| 30 | Groll 4 | Bell 1 |  |  |  | enemy | ✓ |  |
| 31 | Hook Hermit 2 | Coral island 3 |  |  |  | enemy | ✓ |  |
| 32 | Squib 1 | The first squib |  |  |  | enemy | ✓ |  |
| 33 | Hook Hermit 3 | Coral island 2 |  |  |  | enemy | ✓ |  |
| 34 | Hook Hermit 4 | Coral island 2 |  |  |  | enemy | ✓ |  |
| 35 | Heavy Groll 2 | Bell 1 |  |  |  | enemy | ✓ |  |
| 36 | Hook Hermit 5 | Hornet learns to read |  |  |  | enemy | ✓ |  |
| 37 | Groll 5 | Seagul reef |  |  |  | enemy | ✓ |  |
| 38 | Groll 6 | Seagul reef |  |  |  | enemy | ✓ |  |
| 39 | Groll 7 | Seagul reef |  |  |  | enemy | ✓ |  |
| 40 | Saltspore 1 | Some saltspores |  |  |  | enemy | ✓ |  |
| 41 | Saltspore 2 | Some saltspores |  |  |  | enemy | ✓ |  |
| 42 | Saltspore 3 | Squibiest jiggiest |  |  |  | enemy | ✓ |  |
| 43 | Saltspore 4 | Squibiest jiggiest |  |  |  | enemy | ✓ |  |
| 44 | Saltspore 5 | Coral island 1 |  |  |  | enemy | ✓ |  |
| 45 | Saltspore 6 | Coral island 1 |  |  |  | enemy | ✓ |  |
| 46 | Saltspore 7 | Coral island 1 |  |  |  | enemy | ✓ |  |
| 47 | Fishing Spot 1 — Bay Reef Left | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 48 | Fishing Spot 2 — Bay Reef Mid | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 49 | Fishing Spot 3 — Bay Reef Right | Fishing Spot 3 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Sharpshoal Reef (Bay_Island_Test)](../00-annotations/undersea/sharpshoal-reef-connections.png)](../00-annotations/undersea/sharpshoal-reef-connections.png)

### Checks

[![Checks for Sharpshoal Reef (Bay_Island_Test)](../00-annotations/undersea/sharpshoal-reef-checks.png)](../00-annotations/undersea/sharpshoal-reef-checks.png)

### Scene

[![Scene for Sharpshoal Reef (Bay_Island_Test)](../00-annotations/undersea/sharpshoal-reef-scene.png)](../00-annotations/undersea/sharpshoal-reef-scene.png)

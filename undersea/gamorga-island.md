# Gamorga Island (Bay_Island)

**Game ID:** Bay_Island

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | West Coast | ✓ |
| S2 | Central tunnel | ✓ |
| S3 | Rocks | ✓ |
| S4 | Lower left Opening | ✓ |
| S5 | Rosary string tunnel | ✓ |
| S6 | Safe Hole | ✓ |
| S7 | Midway Platform | ✓ |
| S8 | Left Side Lifeblood pump | ✓ |
| S9 | Tunnel with little chud | ✓ |
| S10 | Shell shard alcove | ✓ |
| S11 | Central lifeblood pump | ✓ |
| S12 | Central Chud platform | ✓ |
| S13 | Righ side opening | ✓ |
| S14 | Lifeblood Cocoon 1 | ✓ |
| S15 | Another chud ledge | ✓ |
| S16 | Floating squid ledge | ✓ |
| S17 | Right side lifeblood pump | ✓ |
| S18 | Nondescript platform on right side of gamorga | ✓ |
| S19 | Above the nondescript platform | ✓ |
| S20 | Lot of chuds here | ✓ |
| S21 | Almost at the top | ✓ |
| S22 | Labartory peak | ✓ |
| S23 | Right below the top to simplfy subroom connection | ✓ |
| S24 | Fishing Spot 1 | ✓ |
| S25 | Fishing Spot 2 | ✓ |
| S26 | Fishing Spot 3 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D | door1 | Labartory peak | [Gamorga Laboratory (Bay_Island_Lab)](gamorga-laboratory.md) | L | activate Left Side Lifeblood Pump AND activate Central Lifeblood Pump AND  activate Right Side Lifeblood Pump |  | Verified | ✓ |  |
| B | bot1 | Central tunnel | [Gamorga Basement (Bay_Island_Basement)](gamorga-basement.md) | T | Have Researchers Key |  | Verified | ✓ |  |
| SUB | bot_sub | West Coast | [Seaswimmer Menu (Bay_Submersible)](../fast-travel/seaswimmer-menu.md) | GI | none |  | Verified | ✓ | represents both boatbug and submarine |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | West Coast | Central tunnel | Cling grip right OR sprint right OR faydown cloak OR Clawline right OR sharpdart OR easy beast pogo OR easy scuttlebrace OR medium [hunter,wanderer,seafarer] voltvessels water pogo x 1 OR easy flea brew stall x 2 OR medium plasmium stall x 3 OR ( Ledge grab right AND ( dash right OR drifters cloak OR easy architect charge OR flea brew OR easy plasmium stall x 1 OR medium flintslate stall x 3 OR easy thread storm stall x 2 OR easy cross stitch stall x 3 OR medium pale nails stall x 2 ) ) |  | Verified | ✓ |  |
| 1 | 1 | Central tunnel | West Coast | None |  | Verified | ✓ |  |
| 2 | 2 | Central tunnel | Rocks | Swim OR dash right OR sprint right OR faydown cloak OR Clawline right OR sharpdart OR easy beast pogo OR easy scuttlebrace OR medium [hunter,wanderer,seafarer] voltvessels water pogo x 1 OR easy flea brew stall x 2 OR medium plasmium stall x 3 OR easy architect charge OR ( Ledge grab right AND (  flea brew OR easy plasmium stall x 1 OR medium flintslate stall x 3 OR easy thread storm stall x 2 OR easy cross stitch stall x 3 OR medium pale nails stall x 2 ) ) |  | Verified | ✓ |  |
| 2 | 2 | Rocks | Central tunnel | Swim OR dash left OR sprint left OR faydown cloak OR Clawline left OR sharpdart OR easy beast pogo OR easy scuttlebrace OR medium [hunter,wanderer,seafarer] voltvessels water pogo x 1 OR easy flea brew stall x 2 OR medium plasmium stall x 3 OR easy architect charge OR ( Ledge grab left AND (  flea brew OR easy plasmium stall x 1 OR medium flintslate stall x 3 OR easy thread storm stall x 2 OR easy cross stitch stall x 3 OR medium pale nails stall x 2 ) ) |  | Verified | ✓ |  |
| 3 | 3 | Central tunnel | Lower left Opening | ( Clawline left AND easy shaman pogo AND medium pogo off stalking tokk AND Spike pogo ) OR ( Clawline left AND cling grip left AND spike pogo ) OR ( Cling grip both AND ( clawline left OR sharpdart x 2 ) ) |  | Verified | ✓ |  |
| 4 | 4 | Lower left Opening | Rosary string tunnel | None |  | Verified | ✓ |  |
| 4 | 4 | Rosary string tunnel | Lower left Opening | easy shaman Pogo OR faydown cloak OR cling grip left OR easy beast charge OR easy flea brew stall x 2 OR silk soar OR easy scuttlebrace |  | Verified | ✓ |  |
| 5 | 5 | Rosary string tunnel | West Coast | None |  | Verified | ✓ |  |
| 5 | 5 | West Coast | Rosary string tunnel | Silk SOar OR ( Faydown cloak AND medium shaman pogo ) |  | Verified | ✓ |  |
| 6 | 6 | Lower left Opening | West Coast | None |  | Verified | ✓ |  |
| 6 | 6 | West Coast | Lower left Opening | Silk soar |  | Verified | ✓ |  |
| 7 | 7 | Lower left Opening | Safe Hole | Spike pogo OR clawline right OR ( Sprint right AND faydown cloak AND Drifters cloak AND dash right ) |  | Verified | ✓ |  |
| 7 | 7 | Safe Hole | Lower left Opening | clawline left OR Spike pogo OR drifters cloak |  | Verified | ✓ |  |
| 8 | 8 | Safe Hole | Midway Platform | cling grip right OR scuttlebrace OR silk soar |  | Verified | ✓ |  |
| 8 | 8 | Midway Platform | Safe Hole | None |  | Verified | ✓ |  |
| 9 | 9 | Midway Platform | Left Side Lifeblood pump | Cling grip left OR ( Scuttlebrace AND ( Faydown cloak OR easy shaman pogo OR easy flea brew stall ) ) OR medium pogo off plasmified kuttler |  | Verified | ✓ |  |
| 9 | 9 | Left Side Lifeblood pump | Midway Platform | None |  | Verified | ✓ |  |
| 10 | 10 | Midway Platform | Tunnel with little chud | easy pogo off plasmified kuttler OR faydown cloak OR cling grip right OR silk soar OR ledge grab right OR Scuttlebrace OR easy shaman pogo OR ( medium beast bind stall AND medium beast pogo ) |  | Verified | ✓ |  |
| 10 | 10 | Tunnel with little chud | Midway Platform | None |  | Verified | ✓ |  |
| 11 | 11 | Midway Platform | Central lifeblood pump | NOne |  | Verified | ✓ |  |
| 11 | 11 | Central lifeblood pump | Midway Platform | Silk soar OR easy pogo off plasmified kuttler OR ( Faydown cloak AND ( cling grip either OR ledge grab left OR easy scuttlebrace ) ) |  | Verified | ✓ |  |
| 12 | 12 | Central lifeblood pump | Shell shard alcove | None |  | Verified | ✓ |  |
| 12 | 12 | Shell shard alcove | Central lifeblood pump | spike pogo OR sprint right OR dash right OR drifters cloak OR faydown cloak OR clawline right OR sharpdart OR easy hazard respawn |  | Verified | ✓ |  |
| 13 | 13 | Central lifeblood pump | Central Chud platform | None |  | Verified | ✓ |  |
| 13 | 13 | Central Chud platform | Central lifeblood pump | scuttlebrace OR silk soar OR cling grip right OR ( Faydown cloak AND Cling grip left ) |  | Verified | ✓ |  |
| 14 | 14 | Central Chud platform | Central tunnel | spike pogo OR sprint left OR dash left OR drifters cloak OR faydown cloak OR clawline left OR sharpdart OR easy plasmium stall OR easy flintslate stall OR easy delvers drill stall OR easy flea brew stall OR easy voltvessels stalL OR easy air bind stall OR easy thread storm stall OR easy rune rage stall OR easy cross stitch stall OR easy pale nails stall |  | Verified | ✓ |  |
| 14 | 14 | Central tunnel | Central Chud platform | Silk soar AND ( Clawline right OR sharpdart OR Faydown cloak OR spike pogo ) |  | Verified | ✓ |  |
| 15 | 15 | Central Chud platform | Righ side opening | ( Clawline right OR sharpdart OR spike pogo ) AND ( Cling grip right OR scuttlebrace OR ( Faydown cloak AND cling grip left ) ) |  | Verified | ✓ |  |
| 15 | 15 | Righ side opening | Central Chud platform | Spike pogo OR clawline left OR sharpdart OR ( Faydown cloak AND Drifters cloak ) |  | Verified | ✓ |  |
| 16 | 16 | Righ side opening | Lifeblood Cocoon 1 | None |  | Verified | ✓ |  |
| 16 | 16 | Lifeblood Cocoon 1 | Righ side opening | Silk soar OR cling grip either OR Scuttlebrace OR ( Faydown cloak AND Ledge grab right ) |  | Verified | ✓ |  |
| 17 | 17 | Righ side opening | Another chud ledge | None |  | Verified | ✓ |  |
| 17 | 17 | Another chud ledge | Righ side opening | Faydown cloak OR ( ( clawline both OR Dash both OR Sharpdart x 2 OR drifters cloak ) AND ( Cling grip left OR ledge grab left ) ) |  | Verified | ✓ |  |
| 18 | 18 | Lifeblood Cocoon 1 | Floating squid ledge | None |  | Verified | ✓ |  |
| 18 | 18 | Floating squid ledge | Lifeblood Cocoon 1 | medium pogo off plasmified kuttler OR silk soar OR ( ( cling grip right OR scuttlebrace ) AND ( Faydown cloak OR ( Cling grip left AND ( easy shaman pogo OR clawline right OR sharpdart OR dash right OR drifters cloak OR easy plasmium stall OR easy flintslate stall OR easy flea brew stall OR easy voltvessels stalL OR easy air bind stall OR easy thread storm stall OR easy rune rage stall OR easy cross stitch stall OR easy pale nails stall ) ) ) ) |  | Verified | ✓ |  |
| 19 | 19 | Another chud ledge | Floating squid ledge | None |  | Verified | ✓ |  |
| 19 | 19 | Floating squid ledge | Another chud ledge | Ledge grab left OR medium pogo off plasmified kuttler OR cling grip left OR faydown cloak OR scuttlebrace OR silk soar OR ( ( cling grip right OR ledge grab right ) AND ( Easy shaman pogo OR easy beast bind stall OR easy beast charge OR easy beast pogo OR easy flea brew stall OR easy voltvessels stall OR easy delvers drill stall OR easy seafarer pogo OR easy plasmium stall OR easy rune rage stall OR easy thread storm stall OR easy pale nails stall OR medium silkspear stall ) ) |  | Verified | ✓ |  |
| 20 | 20 | Floating squid ledge | Right side lifeblood pump | Sprint right OR clawline right OR sharpdart x 3 OR faydown cloak OR drifters cloak OR ( dash right AND ledge grab right ) OR ( easy flea brew stall x 2 AND easy voltvessels stall x 3 ) |  | Verified | ✓ |  |
| 20 | 20 | Right side lifeblood pump | Floating squid ledge | Clawline left OR Sharpdart x 3 OR ( flea brew AND faydown cloak ) |  | Verified | ✓ |  |
| 21 | 21 | Floating squid ledge | Rocks | None |  | Verified | ✓ |  |
| 22 | 22 | Righ side opening | Nondescript platform on right side of gamorga | easy silk soar cancel x 1 OR ( ( Clawline right OR medium flea brew stall x 2 )AND Faydown cloak ) |  | Verified | ✓ |  |
| 22 | 22 | Nondescript platform on right side of gamorga | Righ side opening | None |  | Verified | ✓ |  |
| 23 | 23 | Nondescript platform on right side of gamorga | Lot of chuds here | Scuttlebrace OR cling grip either |  | Verified | ✓ |  |
| 23 | 23 | Lot of chuds here | Nondescript platform on right side of gamorga | None |  | Verified | ✓ |  |
| 24 | 24 | Nondescript platform on right side of gamorga | Above the nondescript platform | Silk soar AND faydown cloak |  | Verified | ✓ |  |
| 24 | 24 | Above the nondescript platform | Nondescript platform on right side of gamorga | None |  | Verified | ✓ |  |
| 25 | 25 | Lot of chuds here | Above the nondescript platform | medium pogo off plasmified kuttler OR ledge grab right OR cling grip right OR scuttlebrace OR faydown cloak OR easy voltvessels stall OR easy delvers drill stall OR easy seafarer pogo OR easy plasmium stall OR easy beast charge OR easy shaman pogo |  | Verified | ✓ |  |
| 25 | 25 | Above the nondescript platform | Lot of chuds here | None |  | Verified | ✓ |  |
| 26 | 26 | Lot of chuds here | Central lifeblood pump | None |  | Verified | ✓ |  |
| 26 | 26 | Central lifeblood pump | Lot of chuds here | Faydown cloak AND ( Cling grip right OR scuttlebrace ) |  | Verified | ✓ |  |
| 27 | 27 | Above the nondescript platform | Almost at the top | Ledge grab either OR cling grip either OR faydown cloak OR silk soar OR easy plasmium stall OR CBT Damage boost OR easy beast bind stall OR easy beast charge OR easy voltvessels stall OR easy delvers drill stall OR easy seafarer pogo OR easy shaman pogo |  | Verified | ✓ |  |
| 27 | 27 | Almost at the top | Above the nondescript platform | None |  | Verified | ✓ |  |
| 28 | 28 | Lot of chuds here | Almost at the top | medium pogo off stalking tokk OR cling grip either OR scuttlebrace OR Silk soar |  | Verified | ✓ |  |
| 28 | 28 | Almost at the top | Lot of chuds here | None |  | Verified | ✓ |  |
| 29 | 29 | Almost at the top | Right below the top to simplfy subroom connection | Silk soar OR cling grip left OR scuttlebrace OR ( faydown cloak AND ( cling grip right OR ledge grab left OR easy shaman pogo OR easy delvers drill stall OR easy seafarer pogo OR easy voltvessels stall OR Easy plasmium stall ) ) OR ( Medium damage boost ( Lightning strike ) AND Easy drill crystal pogo ) |  | Verified | ✓ |  |
| 29 | 29 | Right below the top to simplfy subroom connection | Almost at the top | None |  | Verified | ✓ |  |
| 30 | 30 | Labartory peak | Tunnel with little chud | spike pogo OR clawline left OR drifters cloak OR faydown cloak OR dash left OR easy plasmium stall OR easy flintslate stall OR easy delvers drill stall OR easy flea brew stall OR easy voltvessels stalL OR easy air bind stall OR easy thread storm stall OR easy rune rage stall OR easy cross stitch stall OR easy pale nails stall |  | Verified | ✓ |  |
| 30 | 30 | Tunnel with little chud | Labartory peak | Cling grip right AND ( Spike pogo OR clawline right OR sharpdart OR faydown cloak ) |  | Verified | ✓ |  |
| 31 | 31 | Labartory peak | Tunnel with little chud | None |  | Verified | ✓ |  |
| 32 | 32 | West Coast | Lower left Opening | Faydown cloak AND ( Cling grip left OR medium pogo Off stalking tokk ) |  | Verified | ✓ |  |
| 32 | 32 | Lower left Opening | West Coast | None |  | Verified | ✓ |  |
| 33 | 33 | Tunnel with little chud | Left Side Lifeblood pump | ledge grab left OR cling grip left OR sprint left OR dash left OR faydown cloak OR drifters cloak OR clawline left OR sharpdart OR easy plasmium stall OR easy flintslate stall OR easy delvers drill stall OR easy flea brew stall OR easy voltvessels stalL OR easy air bind stall OR easy thread storm stall OR easy rune rage stall OR easy cross stitch stall OR easy pale nails stall |  | Verified | ✓ |  |
| 33 | 33 | Left Side Lifeblood pump | Tunnel with little chud | sprint Right OR dash Right OR faydown cloak OR drifters cloak OR clawline Right OR sharpdart OR easy plasmium stall OR easy flintslate stall OR easy delvers drill stall OR easy flea brew stall OR easy voltvessels stalL OR easy air bind stall OR easy thread storm stall OR easy rune rage stall OR easy cross stitch stall OR easy pale nails stall |  | Verified | ✓ |  |
| 34 | 34 | Right below the top to simplfy subroom connection | Labartory peak | Faydown cloak OR medium plasmium stall x 4 OR ( ( Dash Right OR Sprint right OR drifters cloak OR clawline right OR sharpdart ) AND ( ledge grab left OR cling grip left OR easy seafarer pogo OR easy delvers drill stall OR easy shaman pogo ) AND ( Ledge grab left OR dash left OR sprint left OR drifters cloak OR faydown cloak OR clawline left OR sharpdart OR easy flintslate stall OR easy delvers drill stall OR easy flea brew stall OR easy voltvessels stalL OR easy air bind stall OR easy thread storm stall OR easy rune rage stall OR easy cross stitch stall OR easy pale nails stall ) ) |  | Verified | ✓ |  |
| 34 | 34 | Labartory peak | Right below the top to simplfy subroom connection | None |  | Verified | ✓ |  |
| 31 | 31 | Tunnel with little chud | Labartory peak | Faydown cloak AND Spike pogo |  | Verified | ✓ |  |
| F1 | Fishing 1 | West Coast | Fishing Spot 1 | None |  | Verified |  |  |
| F2 | Fighing 2 | West Coast | Fishing Spot 2 | None |  | Verified |  |  |
| F3 | Fishing 3 | Central tunnel | Fishing Spot 2 | None |  | Verified |  |  |
| F4 | Fishing 4 | Central tunnel | Fishing Spot 3 | None |  | Verified |  |  |
| F5 | Fishing 5 | Rocks | Fishing Spot 3 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Gamorga Shell Shard Cache #3 | Shell shard alcove | None |  | Verified | resource | ✓ |  |
| 2 | Gamorga Rosary string | Rosary string tunnel | None |  | Verified | collectible | ✓ |  |
| 3 | Gamorga Shell Shard Cache #2 | Shell shard alcove | None |  | Verified | resource | ✓ |  |
| 4 | Gamorga Shell Shard Cache #1 | Shell shard alcove | None |  | Verified | resource | ✓ |  |
| 5 | Boat Bench | West Coast | None |  | Verified | bench | ✓ |  |
| 6 | Left Side Lifeblood Pump | Left Side Lifeblood pump | None |  | Verified | switch | ✓ |  |
| 7 | Central Lifeblood Pump | Central lifeblood pump | None |  | Verified | switch | ✓ |  |
| 8 | Right side Lifeblood Pump | Right side lifeblood pump | None |  | Verified | switch | ✓ |  |
| 9 | Plasmified Kuttler 1 | Lot of chuds here | None |  | Verified | enemy | ✓ |  |
| 10 | Plasmified Kuttler 2 | Central lifeblood pump | None |  | Verified | enemy | ✓ |  |
| 11 | Plasmified Kuttler 3 | Floating squid ledge | None |  | Verified | enemy | ✓ |  |
| 12 | Plasmified Kuttler 4 | Central tunnel | None |  | Verified | enemy | ✓ |  |
| 13 | Plasmified Kuttler 5 | Left Side Lifeblood pump | None |  | Verified | enemy | ✓ |  |
| 14 | Creeping Tokk 1 | Lot of chuds here | None |  | Verified | enemy | ✓ |  |
| 15 | Creeping Tokk 2 | Central tunnel | None |  | Verified | enemy | ✓ |  |
| 16 | Creeping Tokk 3 | Lower left Opening | None |  | Verified | enemy | ✓ |  |
| 17 | Creeping Tokk 4 | Right below the top to simplfy subroom connection | None |  | Verified | enemy | ✓ |  |
| 18 | Creeping Tokk 5 | Another chud ledge | None |  | Verified | enemy | ✓ |  |
| 19 | Creeping Tokk 6 | Tunnel with little chud | None |  | Verified | enemy | ✓ |  |
| 20 | Creeping Tokk 7 | Lower left Opening | None |  | Verified | enemy | ✓ |  |
| 21 | Creeping Tokk 8 | Central Chud platform | spike pogo OR sprint left OR dash left OR drifters cloak OR faydown cloak OR clawline left OR sharpdart OR easy plasmium stall OR easy flintslate stall OR easy delvers drill stall OR easy flea brew stall OR easy voltvessels stalL OR easy air bind stall OR easy thread storm stall OR easy rune rage stall OR easy cross stitch stall OR easy pale nails stall |  | Verified | enemy | ✓ |  |
| 22 | Stalking Tokk 1 | West Coast | Faydown cloak OR silk soar |  | Verified | enemy | ✓ |  |
| 23 | Stalking Tokk 2 | Lot of chuds here | None |  | Verified | enemy | ✓ |  |
| 24 | Stalking Tokk 3 | Labartory peak | None |  | Verified | enemy | ✓ |  |
| 25 | Groll 1 | Right side lifeblood pump | None |  | Verified | enemy | ✓ |  |
| 26 | Groll 2 | Right side lifeblood pump | None |  | Verified | enemy | ✓ |  |
| 27 | Groll 3 | Right side lifeblood pump | None |  | Verified | enemy | ✓ |  |
| 28 | Groll 4 | Right side lifeblood pump | None |  | Verified | enemy | ✓ |  |
| 29 | Groll 5 | Right side lifeblood pump | None |  | Verified | enemy | ✓ |  |
| 30 | Groll 6 | Right side lifeblood pump | None |  | Verified | enemy | ✓ |  |
| 31 | Fishing Spot 1 — Bay Blue Island Left | Fishing Spot 1 | go plasmium fishing OR go fishing |  | Verified | reelbugs | ✓ | only plasmium fishing can actually pull loot up here, normal fishing just doesnt give anything, even junk checks are disabled |
| 32 | Fishing Spot 2 — Bay Blue Island Right | Fishing Spot 2 | go plasmium fishing OR go fishing |  | Verified | reelbugs | ✓ |  |
| 33 | Fishing Spot 3 — Bay Blue Island | Fishing Spot 3 | go plasmium fishing OR go fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Gamorga Island (Bay_Island)](../00-annotations/undersea/gamorga-island-connections.png)](../00-annotations/undersea/gamorga-island-connections.png)

### Checks

[![Checks for Gamorga Island (Bay_Island)](../00-annotations/undersea/gamorga-island-checks.png)](../00-annotations/undersea/gamorga-island-checks.png)

### Scene

[![Scene for Gamorga Island (Bay_Island)](../00-annotations/undersea/gamorga-island-scene.png)](../00-annotations/undersea/gamorga-island-scene.png)

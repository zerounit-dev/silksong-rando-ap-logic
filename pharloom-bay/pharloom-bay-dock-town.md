# Pharloom Bay Dock Town (Bay_01)

**Game ID:** Bay_01

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Pharloom Bay | ✓ |
| S2 | Thou has awoken door | ✓ |
| S3 | Central platforms | ✓ |
| S4 | Top exit | ✓ |
| S5 | OOhh free money | ✓ |
| S6 | You cant swim hornet get back on land | ✓ |
| S7 | Top platform | ✓ |
| S8 | Fishing Spot 1 | ✓ |
| S9 | Fishing Spot 2 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | top1 | Top exit | [Pharloom Bay Upper (Bay_02)](pharloom-bay-upper.md) | B1 | faydown cloak OR cling grip either OR scuttlebrace OR silk soar OR easy [shaman,beast,architect,seafarer] pogo OR easy [plasmium,voltvessels,flea brew,delvers drill,silkspear] stall OR medium [pale nails] stall |  | Verified | ✓ |  |
| T2 | top2 | You cant swim hornet get back on land | [Pharloom Bay Upper (Bay_02)](pharloom-bay-upper.md) | B2 | invalid |  | Verified | ✓ | Prove me wrong but you cant go up here only come down |
| T3 | top3 | You cant swim hornet get back on land | [Pharloom Bay Upper (Bay_02)](pharloom-bay-upper.md) | B3 | invalid |  | Verified | ✓ |  |
| T4 | top4 | You cant swim hornet get back on land | [Pharloom Bay Upper (Bay_02)](pharloom-bay-upper.md) | B4 | invalid |  | Verified | ✓ |  |
| T5 | top5 | You cant swim hornet get back on land | [Pharloom Bay Upper (Bay_02)](pharloom-bay-upper.md) | B5 | invalid |  | Verified | ✓ |  |
| T6 | top6 | You cant swim hornet get back on land | [Pharloom Bay Upper (Bay_02)](pharloom-bay-upper.md) | B6 | invalid |  | Verified |  |  |
| T7 | top7 | You cant swim hornet get back on land | [Pharloom Bay Upper (Bay_02)](pharloom-bay-upper.md) | B7 | invalid |  | Verified |  |  |
| T8 | top8 | You cant swim hornet get back on land | [Pharloom Bay Upper (Bay_02)](pharloom-bay-upper.md) | B8 | invalid |  | Verified |  |  |
| T9 | top9 | You cant swim hornet get back on land | [Pharloom Bay Upper (Bay_02)](pharloom-bay-upper.md) | B9 | invalid |  | Verified |  | how many??? |
| L | left1 | Pharloom Bay | [Pharloom Bay Side Room (Bay_03)](pharloom-bay-side-room.md) | R | none |  | Verified | ✓ |  |
| D1 | door1 | Pharloom Bay | [Pharloom Bay Shop (Bay_Shop)](pharloom-bay-shop.md) | L | none |  | Verified | ✓ |  |
| D2 | door2 | Thou has awoken door | [Pharloom Bay House (Bay_House)](pharloom-bay-house.md) | R | none |  | Verified | ✓ |  |
| SUB | bot_sub | Pharloom Bay | [Seaswimmer Menu (Bay_Submersible)](../fast-travel/seaswimmer-menu.md) | PB | none |  | Verified | ✓ | represents both boatbug and submarine |
| WW | wish wall | Pharloom Bay | [Pharloom Bay Wish Wall](../wish-shop-menus/pharloom-bay-wish-wall.md) | PB | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GAP | A gap slightly too wide makeing lower pharloom bay have to be more than 1 subroom | Pharloom Bay | Thou has awoken door | Sprint left OR dash left OR drifters cloak OR faydown cloak OR clawline left OR silk soar OR sharpdart OR easy hunter pogo OR easy reaper pogo OR easy wanderer charge OR easy architect pogo OR easy beast pogo OR easy witch charge OR medium shaman pogo OR easy thread storm stall OR easy air bind stall OR ledge grab left OR medium seafarer pogo OR medium delvers drill stall OR easy cross stitch stall OR easy rune rage stall OR easy pale nails stall OR easy voltvessels stall OR easy flintslate stall OR easy plasmium stall OR easy flea brew stall  OR easy seafarer charge OR (proficient movement AND cling grip right) |  | Verified | ✓ |  |
| GAP | A gap slightly too wide makeing lower pharloom bay have to be more than 1 subroom | Thou has awoken door | Pharloom Bay | None |  | Verified | ✓ |  |
| PLT | Platform gap | Pharloom Bay | Central platforms | dash right OR sprint right OR drifters cloak OR faydown cloak OR silk soar OR clawline right OR sharpdart OR easy beast pogo OR easy plasmium stall x 2 OR flea brew OR medium voltvessels stall OR ( Ledge grab right AND ( Medium air bind stall OR medium shaman pogo OR easy seafarer charge OR easy plasmium stall x 1 OR architect attack right OR easy voltvessels stall x 1 OR easy thread storm stall OR easy rune rage stall OR medium cross stitch stall OR easy pale nails stall OR easy flintslate stall x 2 OR (proficient movement AND cling grip left)) ) |  | Verified | ✓ |  |
| PLT | Platform gap | Central platforms | Pharloom Bay | None |  | Verified | ✓ |  |
| PL2 | Another gap ever so slightly too tall to reach | Central platforms | Top platform | ( ledge grab either OR cling grip either OR Faydown cloak OR easy shaman pogo OR easy beast charge OR easy plasmium stall OR easy delvers drill stall OR medium seafarer pogo OR easy beast bind stall ) AND ( ( Cling grip left AND ( spike pogo OR clawline right OR dash right OR sharpdart OR easy beast pogo ) ) OR ( Scuttlebrace AND ( spike pogo OR clawline right OR sharpdart OR faydown cloak OR (proficient movement AND dash right)) ) OR ( Faydown cloak AND cling grip right ) ) |  | Verified | ✓ |  |
| PL2 | Another gap ever so slightly too tall to reach | Top platform | Central platforms | None |  | Verified | ✓ |  |
| TOP | Top | Top platform | Top exit | faydown cloak OR silk soar OR ( Cling grip left AND ( Easy air bind stall OR easy thread storm stall OR easy rune rage stall ) ) OR (ledge grab left AND (easy beast bind stall OR easy shaman pogo)) OR (medium beast bind stall AND medium scuttlebrace) |  | Verified | ✓ |  |
| TOP | Top | Top exit | Top platform | None |  | Verified | ✓ |  |
| EGG | Rosary egg | Top platform | OOhh free money | None |  | Verified | ✓ |  |
| EGG | Rosary egg | OOhh free money | Top platform | ( Faydown cloak AND (Spike pogo OR easy damage boost OR cling grip right OR ledge grab right) ) OR Silk soar  OR (clawline right x 3 AND (sharpdart OR run left OR clawline left)) |  | Verified | ✓ | Imo easy silk soar cancel |
| Air | falling | OOhh free money | Pharloom Bay | None |  | Verified | ✓ |  |
| Air | falling | Pharloom Bay | OOhh free money | Silk soar |  | Verified | ✓ |  |
| ALT | alternate path | Central platforms | OOhh free money | ((ledge grab either OR cling grip either OR easy shaman pogo OR easy beast charge OR easy plasmium stall OR easy delvers drill stall OR medium seafarer pogo OR easy beast bind stall) AND clawline right x 3 AND (drifters OR easy [flea brew,plasmium,flintslate,voltvessels] stall x 2))   OR (faydown AND (clawline right x 2 OR (sprint right AND clawline right))) OR (sharpdart 3 AND hard shaman pogo) |  | Verified | ✓ | I'm stunned, nice find!  Also removed spike pogo because it's irrelevant (right clawline is required already, and it's used by interpreter only for cloakless that ofc can't use clawline) |
| F1 | Fishing 1 | Pharloom Bay | Fishing Spot 1 | None |  | Verified |  |  |
| F2 | Fishing 2 | Pharloom Bay | Fishing Spot 2 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Pharloom bay bench | Pharloom Bay | None |  | Verified | bench | ✓ |  |
| 2 | Boat Bench | Pharloom Bay | Invalid |  | Verified | bench | ✓ | can disapear after getting the submarine |
| 3 | barnacle_shell_net_break Small Rosary Variant (2) | OOhh free money | None |  | Verified | resource | ✓ |  |
| 4 | barnacle_shell_net_break Small Rosary Variant (1) | OOhh free money | None |  | Verified | resource | ✓ |  |
| 5 | Rosary Net Central | Central platforms | None |  | Verified | resource | ✓ |  |
| 6 | pharloom bay supplies wish granted | Pharloom Bay | complete THE pharloom bay supplies wish promised |  | Verified | event |  |  |
| 7 | Fishing Spot 1 — Bay Town | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 8 | Fishing Spot 2 — Bay Left | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Pharloom Bay Dock Town (Bay_01)](../00-annotations/pharloom-bay/pharloom-bay-dock-town-connections.png)](../00-annotations/pharloom-bay/pharloom-bay-dock-town-connections.png)

### Checks

[![Checks for Pharloom Bay Dock Town (Bay_01)](../00-annotations/pharloom-bay/pharloom-bay-dock-town-checks.png)](../00-annotations/pharloom-bay/pharloom-bay-dock-town-checks.png)

### Scene

[![Scene for Pharloom Bay Dock Town (Bay_01)](../00-annotations/pharloom-bay/pharloom-bay-dock-town-scene.png)](../00-annotations/pharloom-bay/pharloom-bay-dock-town-scene.png)

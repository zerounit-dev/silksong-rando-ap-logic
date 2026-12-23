# Mount Fay Bench Toll (Bellway_Peak)

**Game ID:** Bellway_Peak

**Contributors:** Pyxl, Hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Lower Area | ✓ |
| S2 | Mid | ✓ |
| S3 | Upper Area | ✓ |
| S4 | Left string | ✓ |
| S5 | Wall | ✓ |
| S6 | Before Bench | ✓ |
| S7 | Behind Wall | ✓ |
| S8 | Mid string | ✓ |
| S9 | Right string | ✓ |
| S10 | Trapdoor | ✓ |
| S11 | Mid R | ✓ |

- **Mid R:**  

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UR | right1 | Mid R | [Mount Fay Ice Lake Platforming Room (Peak_04)](mount-fay-ice-lake-platforming-room.md) | L | None |  | Verified | ✓ |  |
| LR | right2 | Behind Wall | [Memory Crystal (Bellway_Peak_02)](memory-crystal.md) | L | None |  | Verified | ✓ | Can Be Broken From Both sides |
| C | top1 | Upper Area | [Mount Fay Lower Slope (Peak_05)](mount-fay-lower-slope.md) | F | None |  | Verified | ✓ |  |
| UL | left1 | Mid | [Mount Fay Mask Shard (Peak_04c)](mount-fay-mask-shard.md) | UR | None |  | Verified | ✓ |  |
| LL | left2 | Before Bench | [Mount Fay Mask Shard (Peak_04c)](mount-fay-mask-shard.md) | LR | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MTU | MidToUpper | Mid | Upper Area | ( Cling Grip right AND (ledge grab left OR cling grip left OR easy shaman pogo OR medium beast pogo) AND ( Drifters Cloak OR Faydown Cloak OR Clawline Right OR sharpdart OR run right OR easy [flea brew,plasmium] stall x 2 OR hard [parry,pale nails] stall x 4 OR hard voltvessels stall x 2 OR (hard bind stall AND hard [thread storm,rune rage] stall x 2))) OR   (easy scuttlebrace AND run right AND (ledge grab left OR cling grip left OR easy shaman pogo)) OR easy shaman scuttle slide OR  (faydown AND (easy scuttlebrace OR (proficient movement AND cling grip left) OR (ledge grab left AND (run right OR flea brew jump OR clawline left x 1 OR sharpdart OR easy shaman pogo OR easy [thread storm,parry,rune rage,plasmium,flea brew,flintslate] stall x 1 OR medium [air bind,pale nails] stall x 1)))) OR silk soar x 1 |  | Verified | ✓ | Elegant syntax divided in three parts, cling grip right, scuttlebrace or faydown  Against all odds, pale nails syntax is still correct after SoS change |
| MTU | MidToUpper | Upper Area | Mid | none (falling) |  | Verified | ✓ | and snowing! <3 December |
| R4 | Rosaries4MidtoLeftStr | Mid | Left string | Cling Grip left OR Silk Soar OR Ledge grab Left OR Faydown Cloak OR shaman attack up OR easy shaman pogo OR medium beast pogo OR easy [thread storm,sting shard,curveclaw,voltvessels] use OR medium [conchcutter,rune rage] use OR hard cogwork wheel use  OR (easy [threefold pin,pimpillo,conchcutter] use AND (ledge grab right OR drifter's cloak OR sharpdart OR clawline right OR run right OR easy [air bind, parry, pale nails, plasmium, voltvessels, flintslate] stall OR flea brew OR easy [hunter, reaper, architect] pogo OR easy wanderer needle strike OR medium witch pogo)) |  | Verified | ✓ | All syntax here should be always possible, even after lever flipping |
| R5 | Rosaries5MidtoMiddleStr | Mid | Mid string | Cling Grip left OR Silk Soar OR Ledge grab Left OR Faydown Cloak OR shaman attack up OR easy shaman pogo OR medium beast pogo OR easy [thread storm,sting shard,curveclaw,voltvessels] use OR medium [conchcutter,rune rage] use OR hard cogwork wheel use  OR [witch,seafarer] attack up OR [hunter,reaper,architect] longclaw up OR easy reaper charge  OR (easy [threefold pin,pimpillo,conchcutter] use AND (ledge grab right OR drifter's cloak OR sharpdart OR clawline right OR run right OR easy [air bind, parry, pale nails, plasmium, voltvessels, flintslate] stall OR flea brew OR easy [hunter, reaper, architect] pogo OR easy wanderer needle strike OR medium witch pogo)) |  | Verified | ✓ | Rune rage is labeled as medium because its 50/50. |
| R6 | Rosaries6MidtoRightStr | Mid | Right string | Cling Grip left OR Silk Soar OR Ledge grab Left OR Faydown Cloak OR shaman attack up OR easy shaman pogo OR medium beast pogo OR easy [thread storm,sting shard,curveclaw,voltvessels] use OR medium [conchcutter,rune rage] use OR hard cogwork wheel use  OR (easy [pimpillo,conchcutter] use AND (ledge grab right OR drifter's cloak OR sharpdart OR clawline right OR run right OR easy [air bind, parry, pale nails, plasmium, voltvessels, flintslate] stall OR flea brew OR easy [hunter, reaper, architect] pogo OR easy wanderer needle strike OR medium witch pogo)) |  | Verified | ✓ | And for Cogwheel, be as high as possible near ledge grab location. Good luck.  Also, threefold pin is the only red tool that can't destroy all rosaries from the Mid R. |
| R1 | Rosaries1UppertoLeftStr | Upper Area | Left string | drifters OR clawline left x 1 OR dash left OR sharpdart OR easy architect pogo OR easy wanderer charge OR easy [flea brew,plasmium] stall x 3 OR easy [silkspear, original silkshot] use OR medium flea brew stall x 2 OR medium [flintslate,parry,pale nails] stall x 4 |  | Verified | ✓ | R1-R3 syntax does NOT account tool combos that can be reached from Mid. Only those combinations that can be reached from Upper Area only |
| R2 | Rosaries2UppertoMidStr | Upper Area | Mid string | drifters OR clawline left x 1 OR dash left OR sharpdart OR easy architect pogo OR easy wanderer charge OR easy [flea brew,plasmium] stall x 3 OR easy [silkspear, original silkshot] use OR medium flea brew stall x 2 OR medium [flintslate,parry,pale nails] stall x 4 |  | Verified | ✓ | For now, I'm only writing ways to destroy rosary strings without room reloads. There are so many other ways for grabbing them. And going back through countless transitions with bad ER rng... not enjoybale. Maybe CBT one day. |
| R3 | Rosaries3UprToRightStr | Upper Area | Right string | drifters OR clawline left x 1 OR dash left OR sharpdart OR easy architect pogo OR easy wanderer charge OR easy [flea brew,plasmium] stall x 3 OR easy [silkspear, original silkshot] use OR medium flea brew stall x 2 OR medium [flintslate,parry,pale nails] stall x 4   OR easy hunter charge |  | Verified | ✓ | Btw, silkspear use is massively underused. Like, it's no doubt it is the worst silk skill in silksong randomizer, even if the only one absolutely required |
| MC | Mid Connector | Mid | Mid R | ledge grab right OR easy [air bind, thread storm, parry, rune rage, pale nails, plasmium, voltvessels, flintslate, flea brew] stall OR flea brew OR easy [hunter, reaper, beast, seafarer] pogo OR easy [wanderer, reaper, beast, architect, witch, shaman] needle strike OR medium [witch, shaman] pogo OR sharpdart OR clawline right OR run right OR cling grip right OR architect hit right OR drifter's cloak OR faydown cloak OR silk soar OR easy naked pogo |  | Verified | ✓ | Lever activation is permanent, so it could make softlocks, especially with entrance randomizer  Alternatively, lever rando could make traversal incorrectly in logic. |
| MC | Mid Connector | Mid R | Mid | none |  | Verified | ✓ | In 95% cases, locked trapdoor. If you play with lever or entrance rando and complains that this pogo is not free, git gud. It is free, either by jumping over trapdoor, or falling into lever location and performing easy background object pogo, depending on current crest. |
| LTB | LeftToBeforewall | Lower Area | Before Bench | complete Mount Fay Bench Toll OR Ledge Grab Left OR Faydown Cloak OR Cling Grip Left OR Silk Soar OR   (hard hunter pogo AND hard [flea brew,voltvessels] stall x 1) OR (hard wanderer pogo AND hard voltvessels stall x 1) OR hard architect pogo OR hard plasmium stall OR easy [reaper,beast,shaman] pogo (backround object pogo, barely possible with witch & plasmium. I suppose there is a chance Sea of Sorrow seafarer crest AND plasmium could not make it.) OR hard seafarer pogo (Nevermind, it can make it on its own.) |  | Verified | ✓ | Lack of renewable rosaries could make it incorrectly in logic |
| LTB | LeftToBeforewall | Before Bench | Lower Area | none (falling) |  | Verified | ✓ |  |
| MTB | MidtoBeforewall | Mid | Before Bench | Complete Mount Fay Bench Toll Trapdoor Lever AND (drifters OR dash left OR clawline left x 1 OR sharpdart OR easy [hunter,architect] pogo OR easy [flea brew,plasmium] stall x 1 OR easy [thread storm,parry,pale nails,flintslate,voltvessels] stall x 2 ) |  | Verified | ✓ | This part of syntax account for ways that cannot be done by LTB transition. |
| MTB | MidtoBeforewall | Before Bench | Mid | Complete Mount Fay Bench Toll Trapdoor Lever AND  (Faydown Cloak OR Silk Soar OR Cling Grip Right OR ((Ledge Grab Left OR Cling Grip Left OR Easy Beast Pogo OR Scuttlebrace) AND (Progressive Swift Step 1 right OR Clawline right x 1 OR (Drifters Cloak AND Ledge Grab Right)))  OR (complete Mount Fay Bench Toll AND (ledge grab left OR cling grip left OR easy scuttlebrace OR (medium [hunter,architect] pogo AND medium plasmium stall) OR easy [reaper,wanderer,beast,shaman] pogo OR easy architect charge OR (easy [witch,architect] pogo AND (run left OR clawline left OR sharpdart (background object pogo)))))) |  | Verified | ✓ | Replaced archived Lower Area to Mid subroom transiton (now oneway TDD), because MTB can met its requirements more often |
| TD | Trapdoor | Before Bench | Trapdoor | silk soar OR faydown OR (attack up AND complete Mount Fay Bench Toll) OR (attack left AND (complete Mount Fay Bench Toll OR run right OR clawline right OR sharpdart OR (drifters AND ledge grab right))) OR (cling grip right AND (attack left OR proficient movement)) OR (easy flea brew stall x 2 AND ledge grab right) |  | Verified | ✓ | This transition is only for lever logic  Welcome to trapdoor syntax, remember that all of those are one ways, because sometimes you could reach this lever with attack left without reaching its respective platform |
| TDM | Trapdoor Mid | Mid | Trapdoor | Complete Mount Fay Bench Toll Trapdoor Lever |  | Verified | ✓ | Lever activation is permanent |
| TDD | Trapdoor Drop | Mid | Lower Area | Complete Mount Fay Bench Toll Trapdoor Lever |  | Verified | ✓ | Lever activation is permanent |
| W1 | Wall1left | Lower Area | Wall | break wall right |  | Verified | ✓ | can be destroyed with pogos => not atk right  changed to classic break wall right. |
| W2 | Wall2right | Behind Wall | Wall | break wall left |  | Verified | ✓ | can be destroyed with pogos => not needle left  changed to classic break wall right. |
| BW | Breakable Wall | Behind Wall | Lower Area | Complete Mount Fay Bench Toll Wall |  | Verified | ✓ |  |
| BW | Breakable Wall | Lower Area | Behind Wall | Complete Mount Fay Bench Toll Wall |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Mount Fay - Rosary Cache #1 | Left string | none |  | Verified | resource | ✓ | old syntax: Cling Grip left OR Silk Soar OR Ledge grab Left OR Faydown Cloak |
| 2 | Mount Fay - Rosary Cache #2 | Mid string | none |  | Verified | resource | ✓ |  |
| 3 | Mount Fay - Rosary Cache #3 | Right string | none |  | Verified | resource | ✓ |  |
| 4 | Mount Fay Bench Toll Trapdoor Lever | Trapdoor | flip switch either |  | Verified | switch | ✓ | old syntax: Faydown Cloak OR Silk Soar OR ( Cling Grip Both AND Clawline Both ) OR ( Ledge Grab Both AND ( Dash Both OR Clawline Both OR Drifters Cloak ) ) |
| 5 | Mount Fay Bench Toll Wall | Wall | break wall either |  | Verified | blockade | ✓ | can be destroyed with pogos |
| 6 | Mount Fay Bench Toll | Lower Area | complete Mount Fay Bench Toll Lock |  | Verified | bench | ✓ |  |
| 7 | Mount Fay Bench Toll Lock | Lower Area | Spend 60 rosaries |  | Verified | lock | ✓ |  |

## Notes

MASSIVE OVERHAUL 12/01/26 by Hutyrix, feel free to roast me on discord

I strongly believe it is in good shape to release for not only 0.6.0, but also for breakable wall/lever/attack rando.

## Room Images

### Connections

[![Connections for Mount Fay Bench Toll (Bellway_Peak)](../00-annotations/mount-fay/mount-fay-bench-toll-connections.png)](../00-annotations/mount-fay/mount-fay-bench-toll-connections.png)

### Checks

[![Checks for Mount Fay Bench Toll (Bellway_Peak)](../00-annotations/mount-fay/mount-fay-bench-toll-checks.png)](../00-annotations/mount-fay/mount-fay-bench-toll-checks.png)

### Scene

[![Scene for Mount Fay Bench Toll (Bellway_Peak)](../00-annotations/mount-fay/mount-fay-bench-toll-scene.png)](../00-annotations/mount-fay/mount-fay-bench-toll-scene.png)

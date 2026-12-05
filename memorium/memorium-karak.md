# Memorium Karak (Arborium_06)

**Game ID:** Arborium_06

**Contributors:** heric, Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Right side | ✓ |
| S2 | Middle | ✓ |
| S3 | Left side | ✓ |
| S4 | left and up | ✓ |
| S5 | platform | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | Right side | [Memorium Seed Shooty (Arborium_03)](memorium-seed-shooty.md) | UT | none |  | Verified | ✓ |  |
| B | bot1 | Middle | [Memorium Water Room (Arborium_05)](memorium-water-room.md) | T | complete Water karak ceiling IN Memorium water room |  | Verified | ✓ | one way wall |
| L | left1 | Left side | [Memorium Start Shaft (Arborium_01)](memorium-start-shaft.md) | R | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| rm | blind gameplay | Right side | Middle | easy enemy pogo OFF crustcrag OR ledge grab either OR faydown cloak OR silk soar x 1 OR cling grip either |  | Verified | ✓ |  |
| mr | middle --> right | Middle | Right side | easy beast charge OR easy enemy pogo OFF driznit OR faydown OR (clawline right x 1 AND easy pogo off crustcrag) OR (cling grip left AND (sharpdart x 1 OR dash right OR drifters)) OR    ((ledge grab right OR (cling grip right AND proficient movement)) AND (dash right OR sharpdart  x 1 OR clawline right x 1 OR flea brew jump OR easy shaman pogo OR (architect slash right AND proficient movement) OR easy [plasmium,flea brew,voltvessels,thread storm,rune rage,parry,pale nails,air bind] stall)) OR (ledge grab right AND easy flintslate stall)   OR (silksoar x 1 AND (sharpdart x 1 OR clawline right x 1)) |  | Verified | ✓ |  |
| Ml | Middle <-> Left | platform | Left side | easy [architect, wanderer,beast] charge OR easy shaman pogo OR easy beast pogo OR easy hunter pogo OR easy [flintslate,voltvessels,plasmium,flea brew,parry,rune rage,pale nails,thread storm,air bind] stall x 1 OR medium silkspear stall OR sharp dart x 1 OR faydown OR drifters OR dash left OR clawline left x 1 OR cling grip left OR sprint  OR (ledge grab left AND (easy reaper pogo)) |  | Verified | ✓ |  |
| lu | idk | Middle | platform | ((proficient movement AND architect slash right) OR easy shaman pogo OR easy beast pogo OR (easy wanderer needle strike stall AND ledge grab left) OR easy beast charge OR easy architect charge OR sprint OR medium architect pogo OR faydown OR drifters OR clawline left x 1 OR sharpdart x 1 OR flea brew jump OR   (hard enemy pogo off driznit AND easy damage boost x 1)) |  | Verified | ✓ |  |
| ll | smth | Left side | left and up | (cling grip right AND proficient movement) OR hard rune rage use x 1 OR easy [thread storm, curveclaw, voltvessels] use x 1 |  | Verified | ✓ |  |
| rk | rock | platform | left and up | faydown OR ((silksoar x 1 AND (dash left OR clawline left OR sharpdart x 1)) OR (flea brew jump AND ledge grab left) OR  easy [threefold pin,curveclaw,conchcutter,voltvessels,rosary cannon,Silkshot Twelfth Architect,pimpillo,thread storm] use OR medium [throwing ring,rune rage] use) |  | Verified |  |  |
| lp | left to plat | Left side | platform | run right OR faydown OR cling grip left OR easy [architect,beast] charge OR faydown OR dash right OR clawline right x 1 OR sharpdart x 1 OR medium [voltvessels,flea brew,plasmium] stall x 2 OR ((medium flintslate stall x 3 OR easy pale nails stall x 3 OR (easy parry stall AND easy rune rage stall)) AND ledge grab right) |  | Verified |  | theres a couple more spell combos i missed but they also involve tools which can solo so they are very niche combo |
| lu | idk | platform | Middle | medium damage boost OFF Driznarga x 1  OR drifters OR faydown OR easy [shaman,beast,architect,hunter] pogo OR medium reaper pogo OR (ledge grab right AND proficient movement) OR sharpdart x 1 OR clawline right x 1 OR dash right OR sprint right OR easy [plasmium,pale nails,rune rage,thread storm,flea brew,flintslate,voltvessels,air bind] stall OR (proficient movement AND cling grip left) OR easy [beast, architect,wanderer,reaper] charge |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Memorium - Shell Shard Cache #2 | Middle | cling grip right OR ledge grab right OR faydown OR silksoar x 1 OR easy shaman pogo OR  Easy beast needle strike OR  ((ledge grab left OR cling grip left) AND (drifters OR dash right OR clawline right x 1 OR easy beast pogo OR easy hunter pogo OR easy needle strike OR easy thread storm use OR sharpdart x 1 OR easy silkspear use OR easy pale nails use OR easy rune rage stall OR easy rune rage use OR easy [throwing ring,threefold pin,voltvessels] use OR medium [rosary cannon] use))  OR medium plasmium stall x 2  OR (cling grip left AND (easy witch pogo OR attack right OR easy reaper pogo OR easy [plasmium,flintslate,parry, voltvessels, air bind] stall x 1))   OR hard pogo off driznit  OR ((easy beast pogo OR medium flea brew stall OR (easy scuttlebrace AND (drifters OR clawline left x 1 OR easy bind stall OR sharpdart x 1 OR easy pale nails stall x 2 OR flea brew jump))) AND (easy thread storm use x 1 OR easy sting shard use x 1 OR medium curveclaw use x 1 OR witch longclaw up OR (easy pale nails use AND easy [plasmium,flea brew, voltvessels] stall x 1))) |  | Verified | resource | ✓ | prob missed a tool tbh  also some stuff with architect right attack but just no good requirement to label it as |
| 2 | Memorium - Shell Shard Cache #1 | left and up | none |  | Verified | resource |  |  |
| 3 | Crustcrag 1 | Right side | easy enemy pogo OFF crustcrag OR ledge grab either OR faydown cloak OR silk soar x 1 OR cling grip either |  | Verified | enemy | ✓ | two of the crust crags are labeled as 1 in debug enmey thingy so idk which is 1 |
| 4 | Driznarga 1 | platform | nada |  | Verified | enemy | ✓ | you can hit them with tools and stuff from other subrooms |
| 5 | Driznit 1 | Middle | zilch |  | Verified | enemy | ✓ |  |
| 6 | Crustcrag 2 | Right side | None |  | Verified | enemy | ✓ |  |
| 7 | Crustcrag 3 | platform | None |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Memorium Karak (Arborium_06)](../00-annotations/memorium/memorium-karak-connections.png)](../00-annotations/memorium/memorium-karak-connections.png)

### Checks

[![Checks for Memorium Karak (Arborium_06)](../00-annotations/memorium/memorium-karak-checks.png)](../00-annotations/memorium/memorium-karak-checks.png)

### Scene

[![Scene for Memorium Karak (Arborium_06)](../00-annotations/memorium/memorium-karak-scene.png)](../00-annotations/memorium/memorium-karak-scene.png)

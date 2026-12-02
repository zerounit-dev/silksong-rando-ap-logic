# Memorium Karak (Arborium_06)

**Game ID:** Arborium_06

**Contributors:** heric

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
| rm | blind gameplay | Right side | Middle | easy enemy pogo OR ledge grab OR faydown cloak OR silk soar | TODO |  | ✓ |  |
| mr | middle --> right | Middle | Right side | easy enemy pogo OR (ledge grab AND (dash OR run)) OR faydown cloak OR dash OR (run AND cling grip) | TODO |  | ✓ | theres also an enemy that you can super easily clawline even on accident to get the height you need but I have no clue what to label that as you can also clawline plus silk soar but it feels like it would fall under a skip of some kind and i feel like easy enemy pogo already covers that  damage boosts arent accounted for but if implemented "OR easy damage boost" that can be |
| Ml | Middle <-> Left | platform | Left side |  |  | Verified | ✓ |  |
| lu | idk | Middle | platform | ((proficient movement AND architect slash right) OR easy shaman pogo OR easy beast pogo OR (easy wanderer needle strike stall AND ledge grab left) OR easy beast charge OR easy architect charge OR sprint OR medium architect pogo OR faydown OR drifters OR clawline left x 1 OR sharpdart x 1 OR flea brew jump OR   (hard enemy pogo off driznit AND easy damage boost x 1)) |  | Verified | ✓ |  |
| ll | smth | Left side | left and up | (cling grip right AND proficient movement) OR hard rune rage use x 1 OR easy [thread storm, curveclaw, voltvessels] use x 1 |  | Verified | ✓ |  |
| rk | rock | platform | left and up | faydown OR ((silksoar x 1 AND (dash left OR clawline left OR sharpdart x 1)) OR  easy [threefold pin,curveclaw,conchcutter,voltvessels,rosary cannon,Silkshot Twelfth Architect,pimpillo,thread storm] use OR medium [throwing ring,rune rage] use) |  | Verified |  |  |
| lp | left to plat | Left side | platform |  |  |  |  |  |
| lu | idk | platform | Middle |  |  |  | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Memorium - Shell Shard Cache #2 | Middle | cling grip right OR ledge grab right OR faydown OR silksoar x 1 OR easy shaman pogo OR  Easy beast needle strike OR  ((ledge grab left OR cling grip left) AND (drifters OR dash right OR clawline right x 1 OR easy beast pogo OR easy hunter pogo OR easy needle strike OR easy thread storm use OR sharpdart x 1 OR easy silkspear use OR easy pale nails use OR easy rune rage stall OR easy rune rage use OR easy [throwing ring,threefold pin,voltvessels] use OR medium [rosary cannon] use))  OR medium plasmium stall x 2  OR (cling grip left AND (easy witch pogo OR attack right OR easy reaper pogo OR easy [plasmium,flintslate,parry, voltvessels, air bind] stall x 1))   OR hard pogo off driznit  OR ((easy beast pogo OR medium flea brew stall OR (easy scuttlebrace AND (drifters OR clawline left x 1 OR easy bind stall OR sharpdart x 1 OR easy pale nails stall x 2 OR flea brew jump))) AND (easy thread storm use x 1 OR easy sting shard use x 1 OR medium curveclaw use x 1 OR witch longclaw up OR (easy pale nails use AND easy [plasmium,flea brew, voltvessels] stall x 1))) |  | Verified | resource |  | prob missed a tool tbh  also some stuff with architect right attack but just no good requirement to label it as |
| 2 | Memorium - Shell Shard Cache #1 | left and up | none |  | Verified | resource |  |  |
| 3 | Crustcrag 1 |  |  |  |  | enemy | ✓ |  |
| 4 | Driznarga 1 | platform | nada |  |  | enemy | ✓ | you can hit them with tools and stuff from other subrooms |
| 5 | Driznit 1 | Middle | zilch |  | Verified | enemy | ✓ |  |
| 6 | Crustcrag 2 |  |  |  |  | enemy | ✓ |  |
| 7 | Crustcrag 3 |  |  |  |  | enemy | ✓ |  |

## Notes

i really shoulda just made that new subroom wayyyy sooner

## Room Images

### Connections

[![Connections for Memorium Karak (Arborium_06)](../00-annotations/memorium/memorium-karak-connections.png)](../00-annotations/memorium/memorium-karak-connections.png)

### Checks

[![Checks for Memorium Karak (Arborium_06)](../00-annotations/memorium/memorium-karak-checks.png)](../00-annotations/memorium/memorium-karak-checks.png)

### Scene

[![Scene for Memorium Karak (Arborium_06)](../00-annotations/memorium/memorium-karak-scene.png)](../00-annotations/memorium/memorium-karak-scene.png)

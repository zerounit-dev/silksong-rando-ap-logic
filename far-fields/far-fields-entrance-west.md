# Far Fields Entrance West (Bone_East_02b)

**Game ID:** Bone_East_02b

**Contributors:** herounit, Pyxl, Cry

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | lower walkway | ✓ |
| S2 | upper right platforms | ✓ |
| S3 | lower right exit platform | ✓ |
| S4 | upper left platforms | ✓ |
| S5 | check alcove | ✓ |
| S6 | alcove statue | ✓ |
| S7 | exit to lower fort | ✓ |
| S8 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UR | right1 | upper right platforms | [Far Fields Wind Shaft (Bone_East_07)](far-fields-wind-shaft.md) | L1 | none |  | Verified | ✓ |  |
| LR | right2 | lower right exit platform | [Far Fields Wind Shaft (Bone_East_07)](far-fields-wind-shaft.md) | L2 | none |  | Verified | ✓ |  |
| L | left1 | lower walkway | [Far Fields Entrance East (Bone_East_02)](far-fields-entrance-east.md) | R | none |  | Verified | ✓ |  |
| C | top3 | exit to lower fort | [Far Fields Fort Lower Passage (Bone_East_16)](far-fields-fort-lower-passage.md) | F | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V1 | vertical 1 | lower walkway | upper right platforms | Faydown Cloak OR Silk soar OR Sharpdart x 3 OR ( ( Sprint Right OR Dash Right OR easy beast pogo OR Clawline right OR Drifters cloak OR easy plasmium stall x 4 OR Easy flea brew stall x 3 ) AND ( Sprint left OR dash left OR ( Ledge grab left AND Drifters cloak ) OR flea brew OR clawline left ) ) |  | Verified | ✓ | Could be useful! https://discord.com/channels/731205301247803413/1546349251099893861/1569890071530708992 |
| V1 | vertical 1 | upper right platforms | lower walkway | none (falling) |  | Verified | ✓ |  |
| LC | lava crossing | lower walkway | lower right exit platform | run Right OR dash right  OR clawline right  OR sharpdart  OR cling grip either  OR silk soar  OR drifter's cloak   OR faydown cloak OR architect slash right OR easy [beast, architect] needle strike OR easy naked pogo  OR easy [hunter, architect, shaman, reaper] pogo |  | Verified | ✓ |  |
| LC | lava crossing | lower right exit platform | lower walkway | run left OR dash left  OR clawline left  OR sharpdart  OR cling grip both  OR silk soar  OR drifter's cloak  OR faydown cloak  OR easy [beast, architect] needle strike OR (ledge grab left AND (easy naked pogo OR easy [hunter, architect, shaman] pogo)) OR (architect slash left AND easy architect pogo) |  | Verified | ✓ |  |
| V2 | vertical 2 | lower walkway | upper left platforms | silk soar |  | Verified | ✓ |  |
| V2 | vertical 2 | upper left platforms | lower walkway | none (falling) |  | Verified | ✓ |  |
| UC | upper crossing | upper right platforms | upper left platforms | run left  OR dash left  OR clawline left  OR sharpdart  OR silk soar  OR drifter's cloak  OR faydown cloak  OR (proficient movement AND cling grip right) |  | Verified | ✓ |  |
| UC | upper crossing | upper left platforms | upper right platforms | run right OR dash right  OR clawline right  OR sharpdart  OR silk soar  OR drifter's cloak  OR faydown cloak  OR cling grip both |  | Verified | ✓ |  |
| V3 | vertical 3 | lower right exit platform | upper right platforms | cling grip right OR silk soar OR Scuttlebrace |  | Verified | ✓ |  |
| V3 | vertical 3 | upper right platforms | lower right exit platform | none (falling) |  | Verified | ✓ |  |
| AC | alcove access | lower walkway | check alcove | ledge grab either OR silk soar OR faydown cloak OR easy shaman pogo OR easy beast needle strike OR (easy [beast, architect, reaper, seafarer] pogo AND easy damage boost off enemy Flapping Fertid) OR cling grip either |  | Verified | ✓ | i love shaman pogo |
| AC | alcove access | check alcove | lower walkway | none (falling) |  | Verified | ✓ |  |
| SAS | statue alcove snipe | lower walkway | check alcove | easy curveclaw use |  | Verified | ✓ |  |
| AS | alcove shard statue | check alcove | alcove statue | none |  | Verified | ✓ |  |
| LFP | lower fort path | upper left platforms | exit to lower fort | ledge grab right OR faydown cloak OR cling grip left OR (cling grip right AND (easy beast pogo OR architect slash right OR flea brew)) OR (elite ball knowledge AND dash either AND (easy beast pogo OR medium [flea brew, plasmium] stall OR medium reaper needle strike OR clawline right OR sharpdart)) OR easy beast needle strike OR easy shaman pogo |  | Verified | ✓ |  |
| LFP | lower fort path | exit to lower fort | upper left platforms | none (falling) |  | Verified | ✓ |  |
| F1 | fih spot walkway | lower walkway | Fishing Spot 1 | none |  | Verified | ✓ |  |
| F2 | fih spot exit | lower right exit platform | Fishing Spot 1 | none |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Far Fields - Entrance - Memorial Shard Statue | check alcove | none |  | Verified | collectible | ✓ | shell shard cache far fields 1 |
| 2 | Skarr Scout 1 | lower walkway | Thread World |  | Verified | enemy | ✓ |  |
| 3 | Skarr Stalker 1 | lower walkway | Thread World |  | Verified | enemy | ✓ |  |
| 4 | Spear Skarr 1 | lower walkway | Thread World |  | Verified | enemy | ✓ |  |
| 5 | Rhinogrund 1 | lower walkway | Can Miss (if killed in church) |  | Verified | enemy | ✓ | FSM Boolean flags: PilgrimsRestDoorBroken, pilbyAtPilgrimsRest |
| 6 | Void Mass 1 | lower walkway | Thread World |  | Verified | enemy | ✓ |  |
| 7 | Skarr Stalker 2 | lower walkway | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 8 | Skarr Scout 2 | lower walkway | Normal World |  | Verified | enemy | ✓ |  |
| 9 | Skarr Scout 3 | lower walkway | Normal World |  | Verified | enemy | ✓ |  |
| 10 | Fertid 1 | lower walkway | Normal World |  | Verified | enemy | ✓ |  |
| 11 | Fertid 2 | upper left platforms | none |  | Verified | enemy | ✓ |  |
| 12 | Flapping Fertid 1 | lower right exit platform | none |  | Verified | enemy | ✓ |  |
| 13 | Flapping Fertid 2 | upper left platforms | Normal World |  | Verified | enemy | ✓ |  |
| 14 | Fertid 3 | upper right platforms | Normal World |  | Verified | enemy | ✓ |  |
| 15 | Flapping Fertid 3 | upper left platforms | Thread World |  | Verified | enemy | ✓ |  |
| 16 | Brushflit 1 | lower walkway | Normal World |  | Verified | enemy | ✓ |  |
| 17 | Brushflit 2 | lower walkway | Normal World |  | Verified | enemy | ✓ |  |
| 18 | Brushflit 3 | lower walkway | Normal World |  | Verified | enemy | ✓ |  |
| 19 | Fishing Spot 1 — Lava Fields Left | Fishing Spot 1 | go lava fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Far Fields Entrance West (Bone_East_02b)](../00-annotations/far-fields/far-fields-entrance-west-connections.png)](../00-annotations/far-fields/far-fields-entrance-west-connections.png)

### Checks

[![Checks for Far Fields Entrance West (Bone_East_02b)](../00-annotations/far-fields/far-fields-entrance-west-checks.png)](../00-annotations/far-fields/far-fields-entrance-west-checks.png)

### Scene

[![Scene for Far Fields Entrance West (Bone_East_02b)](../00-annotations/far-fields/far-fields-entrance-west-scene.png)](../00-annotations/far-fields/far-fields-entrance-west-scene.png)

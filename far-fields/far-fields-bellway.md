# Far Fields Bellway (Bellway_03)

**Game ID:** Bellway_03

**Contributors:** herounit, Cry, Pilky

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | bellway | ✓ |
| S2 | hidden area | ✓ |
| S3 | right exit area | ✓ |
| S4 | thorn path | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | right exit area | [Far Fields Pinstress Attic (Bone_East_09b)](far-fields-pinstress-attic.md) | L | none |  | Verified | ✓ |  |
| L | left1 | bellway | [Far Fields Wind Shaft (Bone_East_07)](far-fields-wind-shaft.md) | R2 | none |  | Verified | ✓ |  |
| BB | door_fastTravelExit | bellway | [Bellway Menu](../fast-travel/bellway-menu.md) | FF | unlock Far Fields - Bellway |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HP | hidden pathway | bellway | hidden area | unlock Far Fields - Bellway Toll Lock |  | Verified | ✓ |  |
| HP | hidden pathway | hidden area | bellway | unlock Far Fields - Bellway Toll Lock |  | Verified | ✓ |  |
| LT | thorn path left | hidden area | thorn path | ( silk soar AND ( faydown OR easy pogo off Vicious Caranid OR ledge grab right OR cling grip right OR easy scuttlebrace OR (elite ball knowledge AND easy [shaman,wanderer,hunter,seafarer] pogo AND (cling grip left OR dash right))) )  OR ( faydown cloak AND (scuttlebrace OR cling grip either ) ) OR ( break blast rock down AND drifter's cloak AND ( cling grip right OR easy scuttlebrace) )  OR ((cling grip left AND ((break blast rock down AND drifters) OR (proficient movement AND (hard bind stall OR cbt shaman pogo OR cbt [voltvessels,flea brew,plasmium,rune rage,cross stitch,thread storm,pale nails] stall))))  AND (easy pogo off Vicious Caranid OR ledge grab right OR (elite ball knowledge AND easy [shaman,wanderer,hunter,seafarer] pogo AND (cling grip left OR dash right)) OR ((clawline left OR sharpdart OR dash left OR proficient movement) AND (clawline right OR sharpdart OR (medium hunter pogo AND medium voltvessels stall))))) |  | Verified | ✓ | there, I think that's better  I will garama and then hegale and then shaw you |
| TP | thorn path right | right exit area | thorn path | silk soar  OR (break blast rock down AND drifter's cloak)   OR (elite ball knowledge AND ((easy [shaman,wanderer,hunter,seafarer] pogo AND faydown) OR (easy [shaman,wanderer] pogo AND (clawline left OR sharpdart OR cling grip left OR easy scuttlebrace OR dash left OR medium pogo off vicious caranid)))) |  | Verified | ✓ |  |
| LT | thorn path left | thorn path | hidden area | none |  | Verified | ✓ |  |
| TP | thorn path right | thorn path | right exit area | none (fall) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Far Fields Bellway Bench | bellway | unlock Far Fields Bellway Bench Lock |  | Verified | bench | ✓ | formerly bench |
| 2 | Far Fields Bellway Bench Lock | bellway | get 30 rosaries |  | Verified | lock | ✓ | formerly bench rosary lock |
| 3 | Far Fields Bellway Toll Lock | bellway | get 40 rosaries |  | Verified | lock | ✓ | formerly bellway rosary lock |
| 4 | Far Fields Bellway | bellway | unlock Far Fields Bellway Toll Lock |  | Verified | travel | ✓ | formerly bellway far fields |
| 5 | Craw Summons | bellway | craw summons ready |  | Verified | collectible |  |  |
| 6 | Vicious Caranid 1 | thorn path | needle any |  | Verified | enemy | ✓ | shell shards |
| 7 | Vicious Caranid 2 | thorn path | Normal World Spawn AND needle any |  | Verified | enemy | ✓ | shell shards |
| 8 | Vicious Caranid 3 | thorn path | needle any |  | Verified | enemy | ✓ | shell shards |

## Notes

you can pogo the thorns in this room too bruh (hunter,wanderer,shaman,seafarer)

## Room Images

### Connections

[![Connections for Far Fields Bellway (Bellway_03)](../00-annotations/far-fields/far-fields-bellway-connections.png)](../00-annotations/far-fields/far-fields-bellway-connections.png)

### Checks

[![Checks for Far Fields Bellway (Bellway_03)](../00-annotations/far-fields/far-fields-bellway-checks.png)](../00-annotations/far-fields/far-fields-bellway-checks.png)

### Scene

[![Scene for Far Fields Bellway (Bellway_03)](../00-annotations/far-fields/far-fields-bellway-scene.png)](../00-annotations/far-fields/far-fields-bellway-scene.png)

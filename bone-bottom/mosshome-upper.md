# Mosshome Upper (Mosstown_02)

**Game ID:** Mosstown_02

**Contributors:** herounit, super epicguy, heric, hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | center platforms | ✓ |
| S2 | ground right | ✓ |
| S3 | ground left | ✓ |
| S4 | spire platforms | ✓ |
| S5 | silkspear passage | ✓ |
| S6 | wall | ✓ |
| S7 | behind wall | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LF | left floor | ground left | [Mosshome Middle (Mosstown_01)](mosshome-middle.md) | C | none |  | Verified | ✓ |  |
| L | left | behind wall | [The Big Fall (Aspid_01)](the-big-fall.md) | MR | none |  | Verified | ✓ |  |
| RF | right floor | ground right | [Mosshome Side Room (Bone_05b)](mosshome-side-room.md) | C | none |  | Verified | ✓ |  |
| R | right | ground right | [Mosshome Druid (Mosstown_02c)](mosshome-druid.md) | L | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RS | right silk blockade | center platforms | ground right | break silk blockade OR ACT 3 OR (Have: Crest Shaman AND (thread storm OR easy pale nails use OR easy parry off [aknid,Pilgrim Groveller] OR medium parry off pilgrim pouncer)) |  | Verified | ✓ | Added homemade break silk blockade logic -Hutyrix, Dec 23 2026 |
| RS | right silk blockade | ground right | center platforms | break silk blockade OR ACT 3 OR (Have: Crest Shaman AND (thread storm OR easy pale nails use)) |  | Verified | ✓ |  |
| GL | left ground crossing | ground left | center platforms | ledge grab right OR cling grip right OR spike pogo OR run right OR dash right OR medium naked pogo OR easy hazard respawn |  | Verified | ✓ | platform above spikes make this way more complicated than it should  no it does not. Spike pogo makes it always in logic unless cloakless, which makes half of this syntax irrelevant, such as: OR faydown OR drifters OR clawline right OR sharpdart OR easy beast pogo OR easy architect charge OR medium seafarer charge. Added medium naked pogo and easy hazard respawn making it always in logic. -Hutyrix, Dec 19 2026 |
| GL | left ground crossing | center platforms | ground left | ledge grab left OR cling grip left OR spike pogo OR run left OR dash left OR CBT Naked pogo OR easy pogo off aknid |  | Verified | ✓ | Always possible, although quite hard |
| LS | left silk blockade | spire platforms | silkspear passage | break silk blockade OR ACT 3 OR (Have: Crest Shaman AND (thread storm OR easy pale nails use)) |  | Verified | ✓ | invisible anti-aknid boxes |
| LS | left silk blockade | silkspear passage | spire platforms | break silk blockade OR ACT 3 OR (Have: Crest Shaman AND (thread storm OR easy pale nails use OR easy parry off aknid)) |  | Verified | ✓ |  |
| RB | rope barrier | silkspear passage | ground left | clear rope platform blockade |  | Verified | ✓ |  |
| RB | rope barrier | ground left | silkspear passage | clear rope platform blockade AND ( ledge grab either OR cling grip either OR faydown OR silk soar OR easy shaman pogo ) |  | Verified | ✓ |  |
| V1 | vertical 1 | center platforms | spire platforms | ledge grab either OR cling grip either OR faydown OR silk soar OR easy scuttlebrace OR easy [shaman,seafarer] pogo OR medium [reaper,beast,architect] pogo (temporary spikes pogo) OR hard [hunter,wanderer] pogo (temporary spikes pogo) OR CBT naked pogo (why team cherry) OR easy pogo off [pilgrim groveller, pilgrim pouncer,aknid] |  | Verified | ✓ | Always possible unless witch cuz downwarping  Someone forgor about aknid |
| V1 | vertical 1 | spire platforms | center platforms | none (falling) |  | Verified | ✓ |  |
| V2 | vertical 2 | ground left | spire platforms | cling grip left |  | Verified | ✓ |  |
| V2 | vertical 2 | spire platforms | ground left | none (falling) |  | Verified | ✓ |  |
| W1 | Wall1left | behind wall | wall | break wall left |  | Verified | ✓ |  |
| W2 | Wall2right | ground left | wall | break wall right |  | Verified | ✓ |  |
| BW | Breakable Wall | behind wall | ground left | prereq Mosshome - Commandment Relic Wall |  | Verified | ✓ |  |
| BW | Breakable Wall | ground left | behind wall | prereq Mosshome - Commandment Relic Wall |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | mosshome moss plaque | center platforms | none |  | Verified | lore | ✓ |  |
| 2 | silkspear | spire platforms | none |  | Verified | collectible | ✓ |  |
| 3 | mosshome rosary cache 3 | spire platforms | none |  | Verified | collectible | ✓ |  |
| 4 | mosshome rosary cache 4 | spire platforms | none |  | Verified | collectible | ✓ |  |
| 5 | frayed rosary string bone bottom silkspear passage | silkspear passage | none |  | Verified | collectible | ✓ |  |
| 6 | rope platform blockade | silkspear passage | cut rope down OR cut rope left OR cut rope right OR cut rope up |  | Verified | blockade | ✓ |  |
| 7 | Mosshome - Commandment Relic Wall | wall | none |  | Verified | blockade | ✓ |  |
| 8 | Aknid 1 | silkspear passage | None |  | Verified | enemy | ✓ |  |
| 9 | Pilgrim Groveller 1 | center platforms | None |  | Verified | enemy | ✓ |  |
| 10 | Pilgrim Pouncer 1 | spire platforms | None |  | Verified | enemy | ✓ |  |
| 11 | Aknid 2 | center platforms | None |  | Verified | enemy | ✓ |  |
| 12 | Pilgrim Pouncer 2 | center platforms | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 13 | Pilgrim Groveller 2 | center platforms | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 14 | Pilgrim Groveller 3 | spire platforms | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 15 | Pilgrim Pouncer 3 | center platforms | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 16 | Overgrown Pilgrim 1 | center platforms | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 17 | Overgrown Pilgrim 2 | spire platforms | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 18 | Void Mass 1 | spire platforms | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 19 | Overgrown Pilgrim 3 | center platforms | Black Thread World Spawn |  | Verified | enemy | ✓ |  |

## Notes

known silk blockade breakers = silk spear, sharpdart, rune rage, weaver silkshot, pimpillo, and needle strikes from hunter, reaper, beast, and shaman
also all other silk skills with Shaman (cross stitch needs to lure an enemy)
also act 3!

## Room Images

### Connections

[![Connections for Mosshome Upper (Mosstown_02)](../00-annotations/bone-bottom/mosshome-upper-connections.png)](../00-annotations/bone-bottom/mosshome-upper-connections.png)

### Checks

[![Checks for Mosshome Upper (Mosstown_02)](../00-annotations/bone-bottom/mosshome-upper-checks.png)](../00-annotations/bone-bottom/mosshome-upper-checks.png)

### Scene

[![Scene for Mosshome Upper (Mosstown_02)](../00-annotations/bone-bottom/mosshome-upper-scene.png)](../00-annotations/bone-bottom/mosshome-upper-scene.png)

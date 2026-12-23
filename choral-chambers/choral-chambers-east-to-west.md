# Choral Chambers East to West (Song_27)

**Game ID:** Song_27

**Contributors:** samupo, Gallos, Hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Left Side | ✓ |
| S2 | Right Side | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T | top1 | Left Side | [Choral Chambers Below Dining (Song_18)](choral-chambers-below-dining.md) | B | invalid |  | Verified | ✓ | One way, can't be used at all from this side even if you entered from it! |
| R | right1 | Right Side | [Grand Bellway Shaft (Song_20)](grand-bellway-shaft.md) | UL | none |  | Verified | ✓ |  |
| L | left1 | Left Side | [Choral Chambers Eastern Shaft (Song_05)](choral-chambers-eastern-shaft.md) | R2 | activate Choral Chambers East to West - Lever |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HC | Horizontal Co(g)nector | Left Side | Right Side | spike pogo OR run right OR dash right OR cling grip either OR ledge grab either OR ((ACT 1 OR ACT 2) AND (elite ball knowledge OR easy pogo off [Cogworker, Choir Flyer, Choir Pouncer] )) |  | Verified | ✓ | Always in logic unless naked or ebk cog pogos  and cling grips, and run right, added choir pouncer, enemies only in act 2, (act 3 reed doesn't spawn after destroying void mass, so logic can be missed) |
| HC | Horizontal Co(g)nector | Right Side | Left Side | spike pogo OR ledge grab either OR cling grip either OR easy pogo off [Cogworker, Choir flyer, Choir Hornhead, Envoy] OR (elite ball knowledge AND (ACT 1 OR ACT 2)) |  | Verified | ✓ | Always in logic unless naked or ebk cog pogos  added cling grips. Very important for songclave start enjoyers! |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Choral Chambers East to West - Lever | Left Side | flip switch left |  | Verified | switch | ✓ |  |
| 2 | Choral Chambers East to West - Second Sentinel Encounter | Right Side | complete THE Second Sentinel Activation |  | Verified | event | ✓ | Spawn conditions: songChevalierActiveInSong_27=true, songChevalierSeenInSong_27=false, songChevalierEncounterCooldown=false, songChevalierQuestReady=false FSM Boolean flags: encounteredSongChevalierBoss |
| 3 | Cogworker 1 | Right Side | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 4 | Cogworker 2 | Right Side | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 5 | Cogworker 3 | Right Side | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 6 | Choir Flyer 1 | Right Side | prereq Choral Chambers East to West - Second Sentinel Encounter |  | Verified | enemy | ✓ | Spawn conditions: songChevalierActiveInSong_27=true, songChevalierSeenInSong_27=false, songChevalierEncounterCooldown=false, songChevalierQuestReady=false |
| 7 | Choir Flyer 2 | Right Side | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 8 | Choir Flyer 3 | Right Side | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 9 | Choir Flyer 4 | Left Side | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 10 | Choir Hornhead 1 | Right Side | prereq Choral Chambers East to West - Second Sentinel Encounter |  | Verified | enemy | ✓ | Spawn conditions: songChevalierActiveInSong_27=true, songChevalierSeenInSong_27=false, songChevalierEncounterCooldown=false, songChevalierQuestReady=false |
| 11 | Choir Hornhead 2 | Right Side | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 12 | Choir Hornhead 3 | Right Side | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 13 | Choir Pouncer 1 | Left Side | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 14 | Envoy 1 | Right Side | prereq Choral Chambers East to West - Second Sentinel Encounter |  | Verified | enemy | ✓ | Spawn conditions: songChevalierActiveInSong_27=true, songChevalierSeenInSong_27=false, songChevalierEncounterCooldown=false, songChevalierQuestReady=false |
| 15 | Envoy 2 | Right Side | Normal World Spawn |  | Verified | enemy | ✓ | FSM Boolean flags: marionettesBurned, marionettesMet |
| 16 | Envoy 3 | Right Side | Normal World Spawn |  | Verified | enemy | ✓ | FSM Boolean flags: marionettesBurned, marionettesMet |
| 17 | Reed 1 | Left Side | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 18 | Void Mass 1 | Left Side | Black Thread World Spawn |  | Verified | enemy | ✓ |  |

## Notes

Door on the east can be only opened from the west
Refined horizontal syntax. Still always in logic unless naked, or unless ebk enabled (cog pogos) -Hutyrix, Dec 14 2026

## Room Images

### Connections

[![Connections for Choral Chambers East to West (Song_27)](../00-annotations/choral-chambers/choral-chambers-east-to-west-connections.png)](../00-annotations/choral-chambers/choral-chambers-east-to-west-connections.png)

### Checks

[![Checks for Choral Chambers East to West (Song_27)](../00-annotations/choral-chambers/choral-chambers-east-to-west-checks.png)](../00-annotations/choral-chambers/choral-chambers-east-to-west-checks.png)

### Scene

[![Scene for Choral Chambers East to West (Song_27)](../00-annotations/choral-chambers/choral-chambers-east-to-west-scene.png)](../00-annotations/choral-chambers/choral-chambers-east-to-west-scene.png)

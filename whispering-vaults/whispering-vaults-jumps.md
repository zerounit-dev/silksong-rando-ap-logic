# Whispering Vaults Jumps (Library_09)

**Game ID:** Library_09

**Contributors:** Rebel, Gallos

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Flea Chase | ✓ |
| S2 | Flea | ✓ |
| S3 | Arena | ✓ |
| S4 | Annoying Ass Jump (Right) | ✓ |
| S5 | Jump 2 | ✓ |
| S6 | Rosary Necklace | ✓ |
| S7 | Room With Stuff | ✓ |
| S8 | Bottom Right Entrance | ✓ |
| S9 | left entry | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B | bot1 | Bottom Right Entrance | [Whispering Vaults Totally Not White Palace (Library_07)](whispering-vaults-totally-not-white-palace.md) | T | None |  | Verified | ✓ | Changed it from Flea Chase to Bottom Right Entrance  - Moriko |
| L | left1 | left entry | [Whispering Vaults Hell (Library_04)](whispering-vaults-hell.md) | TR | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EC | Enter to Chase | Bottom Right Entrance | Flea Chase | Silk soar OR easy scuttlebrace OR cling grip either |  | Verified | ✓ |  |
| EC | Enter to Chase | Flea Chase | Bottom Right Entrance | Nothing. (Fall) |  | Verified | ✓ |  |
| CJ1 | Chase to Jump 1 | Flea Chase | Annoying Ass Jump (Right) | Nothing. |  | Verified | ✓ |  |
| CJ1 | Chase to Jump 1 | Annoying Ass Jump (Right) | Flea Chase | Nothing. |  | Verified | ✓ |  |
| AJ | Annoying Jump | Annoying Ass Jump (Right) | Arena | dash left OR run OR spike pogo OR clawline left OR faydown OR drifters OR ledge grab left OR cling grip left OR easy pogo off reed OR easy naked pogo |  | Verified | ✓ |  |
| AJ | Annoying Jump | Arena | Annoying Ass Jump (Right) | dash right OR run OR spike pogo OR clawline right OR faydown OR drifters OR ledge grab right OR cling grip right OR easy pogo off reed |  | Verified | ✓ |  |
| FG | Flea Get | Flea Chase | Flea | Silk soar x 2 OR (faydown AND cling grip left AND clawline left x 3 AND (easy scuttlebrace OR cling grip right)) OR ((clawline both x 6 OR (clawline left x 5 AND run AND dash right)) AND (cling grip both OR (cling grip either AND easy scuttlebrace))) OR (hard shaman scuttle slide AND clawline left x 3) |  | Verified | ✓ |  |
| FG | Flea Get | Flea | Flea Chase | Nothing. (BIG fall) |  | Verified | ✓ |  |
| J2S | Jump 2 to Stuff | Jump 2 | Room With Stuff | Nothing. |  | Verified | ✓ |  |
| J2S | Jump 2 to Stuff | Room With Stuff | Jump 2 | Nothing. |  | Verified | ✓ |  |
| L2 | left to jump 2 | Arena | Jump 2 | dash left OR run OR spike pogo OR clawline left OR faydown OR drifters  OR easy naked pogo |  | Verified | ✓ |  |
| L2 | left to jump 2 | Jump 2 | Arena | dash right OR run OR spike pogo OR clawline right OR faydown OR drifters |  | Verified | ✓ |  |
| LR | stuff to entry | Room With Stuff | left entry | activate Whispering Vaults: Switch right songlcave |  | Verified | ✓ |  |
| LR | stuff to entry | left entry | Room With Stuff | activate Whispering Vaults: Switch right songlcave |  | Verified | ✓ |  |
| 2R | jump 2 to rosary | Jump 2 | Rosary Necklace | (run AND faydown AND easy beast pogo)  OR (faydown AND spike pogo AND (clawline left OR easy [shaman,beast] pogo)) OR (silk soar AND spike pogo AND (faydown OR (medium silk soar cancel AND (easy [shaman,wanderer,reaper,architect] pogo OR medium [hunter,witch,beast] pogo)))) |  | Verified | ✓ |  |
| 2R | jump 2 to rosary | Rosary Necklace | Jump 2 | spike pogo |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Whispering Vaults: Switch right songlcave | Room With Stuff | attack left OR attack up |  | Verified | switch | ✓ |  |
| 2 | Whispering Vaults: Psalm Cylinder #2 | Room With Stuff | Nothing. |  | Verified | collectible | ✓ |  |
| 3 | Whispering Vaults: Heavy Rosary Necklace #1 | Rosary Necklace | Nothing. |  | Verified | collectible | ✓ |  |
| 4 | Garmond and Zaza Whispering Vault meeting | Arena | ACT 2 AND (complete Garmond and Zaza Meeting Choral Chambers IN corridor to high halls OR complete Garmond and Zaza Meeting Choral Chambers IN choral chambers above spa) |  | Verified | event | ✓ | visit this room then time pass in another zone |
| 5 | Pharlid Diver 1 | Flea Chase | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 6 | Pharlid 1 | Flea Chase | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 7 | Choristor 1 | Flea Chase | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 8 | Choristor 2 | Arena | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 9 | Reed 1 | Annoying Ass Jump (Right) | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 10 | Choir Bellbearer 1 | Arena | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 11 | Garmond_Zaza 1 | Arena | ACT 2 AND combat requirements AND complete Garmond and Zaza Whispering Vault meeting |  | Verified | enemy | ✓ | FSM Boolean flags: garmondFinalQuestReady, garmondEncounterCooldown, garmondLibrarySeen |
| 12 | Choristor 3 | Arena | ACT 2 AND (complete Garmond and Zaza Meeting Choral Chambers IN corridor to high halls OR complete Garmond and Zaza Meeting Choral Chambers IN choral chambers above spa) |  | Verified | enemy | ✓ | FSM Boolean flags: garmondLibrarySeen |
| 13 | Drapefly 1 | Arena | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 14 | Drapefly 2 | Arena | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 15 | Drapelord 1 | Arena | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 16 | Drapelord 2 | Arena | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 17 | Choristor 4 | Flea Chase | Black Thread World Spawn |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Whispering Vaults Jumps (Library_09)](../00-annotations/whispering-vaults/whispering-vaults-jumps-connections.png)](../00-annotations/whispering-vaults/whispering-vaults-jumps-connections.png)

### Checks

[![Checks for Whispering Vaults Jumps (Library_09)](../00-annotations/whispering-vaults/whispering-vaults-jumps-checks.png)](../00-annotations/whispering-vaults/whispering-vaults-jumps-checks.png)

### Scene

[![Scene for Whispering Vaults Jumps (Library_09)](../00-annotations/whispering-vaults/whispering-vaults-jumps-scene.png)](../00-annotations/whispering-vaults/whispering-vaults-jumps-scene.png)

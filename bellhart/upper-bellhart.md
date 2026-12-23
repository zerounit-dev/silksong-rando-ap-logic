# Upper Bellhart (Belltown_04)

**Game ID:** Belltown_04

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Lower Exits | ✓ |
| S2 | Lower Big Room | ✓ |
| S3 | Silver Bell Cubby | ✓ |
| S4 | Central Passage | ✓ |
| S5 | Upper Big room | ✓ |
| S6 | Unsafe Lower Left Landing | ✓ |
| S7 | Stupid room cause of stupid rng | ✓ |

- **Unsafe Lower Left Landing:** [Unsafe] The lower left blockade makes entering from the other side drop you into the void.

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UL | left1 | Upper Big room | [Shellwood Upper Bellhart Entrance (Shellwood_13)](../shellwood/shellwood-upper-bellhart-entrance.md) | R | None |  | Verified | ✓ |  |
| LL | left2 | Unsafe Lower Left Landing | [Shellwood Hidden Bellhart Connection (Shellwood_15)](../shellwood/shellwood-hidden-bellhart-connection.md) | R | clear Lower Left Bell Blockade |  | Verified | ✓ | [UNSAFE ARRIVAL] the blockade does NOT block the inverse exit in shellwood, but does prevent getting into the room safely |
| F | bot1 | Lower Exits | [Widow Boss Fight (Belltown_Shrine)](widow-boss-fight.md) | C | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TS1 | Tall Shaft1 | Lower Exits | Lower Big Room | Ledge Grab Right OR Faydown Cloak OR Scuttlebrace OR Cling Grip Left OR Cling Grip Right OR Silk Soar |  | Verified | ✓ |  |
| TS1 | Tall Shaft1 | Lower Big Room | Lower Exits | Ledge Grab Left OR Faydown Cloak OR Scuttlebrace OR Cling grip Left OR Cling Grip Right |  | Verified | ✓ |  |
| TS2 | Tall Shaft2 | Lower Exits | Silver Bell Cubby | Cling Grip Left OR Cling Grip Right OR Scuttlebrace |  | Verified | ✓ |  |
| TS2 | Tall Shaft2 | Silver Bell Cubby | Lower Exits | None |  | Verified | ✓ |  |
| TS3 | Tall Shaft3 | Lower Big Room | Silver Bell Cubby | Cling Grip left OR Cling Grip Right OR Scuttlebrace |  | Verified | ✓ |  |
| TS3 | Tall Shaft3 | Silver Bell Cubby | Lower Big Room | None |  | Verified | ✓ |  |
| TS4 | Tall Shaft4 | Silver Bell Cubby | Central Passage | Cling Grip Left OR Cling Grip Right OR Scuttlebrace |  | Verified | ✓ |  |
| TS4 | Tall Shaft4 | Central Passage | Silver Bell Cubby | None |  | Verified | ✓ |  |
| US | Upper Shafts | Stupid room cause of stupid rng | Upper Big room | Cling Grip Right OR Cling Grip Left OR Scuttlebrace OR medium pogo off winged furm |  | Verified | ✓ |  |
| US | Upper Shafts | Upper Big room | Stupid room cause of stupid rng | None |  | Verified | ✓ |  |
| BLB | Break Lower Blockade | Lower Exits | Unsafe Lower Left Landing | clear Lower Left Bell Blockade |  | Verified | ✓ |  |
| BLB | Break Lower Blockade | Unsafe Lower Left Landing | Lower Exits | clear Lower Left Bell Blockade |  | Verified | ✓ |  |
| US2 | Upper shaft 2 | Central Passage | Stupid room cause of stupid rng | Cling grip either OR scuttlebrace OR silk soar OR rosary cannon pogo |  | Verified | ✓ |  |
| US2 | Upper shaft 2 | Stupid room cause of stupid rng | Central Passage | None |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Silver Bell Spawn Location #1 | Lower Big Room | None |  | Verified | collectible | ✓ |  |
| 2 | Silver Bell Spawn Location #2 | Lower Big Room | Cling Grip Right OR Cling Grip Left OR Scuttlebrace OR Silk Soar OR ( Ledge grab Right AND Faydown Cloak AND medium pogo off furm AND ( medium Drill Crystal pogo OR Medium shaman pogo OR ( Medium Beast pogo AND medium air bind Stall x 2 ) ) ) |  | Verified | collectible | ✓ | what was the purpose of the soul here? pogo? should be marked as such then with difficulty or "intended" - hero, 12/17 |
| 3 | Rosary Cache: Bellhart #1 | Lower Big Room | Cling Grip Right OR Cling Grip Left OR Scuttlebrace OR Silk Soar |  | Verified | collectible | ✓ |  |
| 4 | Rosary Cache: Bellhart #2 | Lower Big Room | Cling Grip Right OR Cling Grip Left OR Scuttlebrace OR Silk Soar |  | Verified | collectible | ✓ |  |
| 5 | Silver Bell Spawn Location #3 | Silver Bell Cubby | None |  | Verified | collectible | ✓ |  |
| 6 | Silver Bell Spawn Location #4 | Central Passage | None |  | Verified | collectible | ✓ |  |
| 7 | Rosary Cache: Bellhart #3 | Central Passage | None |  | Verified | collectible | ✓ |  |
| 8 | Silver Bell Spawn Location #5 | Upper Big room | None |  | Verified | collectible | ✓ |  |
| 9 | Flea: Bellhart | Upper Big room | Cling Grip Right OR Cling Grip Left OR Scuttlebrace OR Silk Soar OR ( Easy pogo off winged furm AND ( Faydown Cloak OR Drifters Cloak ) ) |  | Verified | collectible | ✓ |  |
| 10 | Lower Left Bell Blockade | Lower Exits | Break Wall Left |  | Verified | blockade | ✓ | can also be broken from the right while falling into the void - hero, 9/30  What does falling into the void even imply - pyxl, 18/10 |
| 11 | Silver Bell Spawn Location #6 | Stupid room cause of stupid rng | None |  | Verified | collectible | ✓ |  |
| 12 | Silver Bell Spawn Location #7 | Upper Big room | Cling Grip Right OR Cling Grip Left OR Scuttlebrace OR Silk Soar OR ( Easy pogo off winged furm AND ( Faydown Cloak OR Drifters Cloak ) ) |  | Verified | collectible | ✓ |  |
| 13 | Winged Furm 1 | Silver Bell Cubby | None |  | Verified | enemy | ✓ |  |
| 14 | Winged Furm 2 | Upper Big room | None |  | Verified | enemy | ✓ |  |
| 15 | Winged Furm 3 | Lower Big Room | None |  | Verified | enemy | ✓ |  |
| 16 | Furm 1 | Upper Big room | Invalid |  | Verified | enemy |  |  |
| 17 | Furm 2 | Lower Big Room | Invalid |  | Verified | enemy |  |  |
| 18 | Furm 3 | Lower Big Room | Invalid |  | Verified | enemy |  |  |
| 19 | Furm 4 | Upper Big room | Invalid |  | Verified | enemy |  |  |
| 20 | Furm Random Spawn 1 | Upper Big room | None |  | Verified | enemy | ✓ |  |
| 21 | Furm Random Spawn 2 | Upper Big room | None |  | Verified | enemy | ✓ |  |
| 22 | Furm Random Spawn 3 | Central Passage | None |  | Verified | enemy | ✓ |  |
| 23 | Furm Random Spawn 4 | Lower Big Room | None |  | Verified | enemy | ✓ |  |
| 24 | Furm Random Spawn 5 | Lower Big Room | None |  | Verified | enemy | ✓ |  |

## Notes

This room has a pool of four Furm that share eight randomized spawn points. - hero, 12/6/26

Need all the bell walls added if anyone has time

## Room Images

### Connections

[![Connections for Upper Bellhart (Belltown_04)](../00-annotations/bellhart/upper-bellhart-connections.png)](../00-annotations/bellhart/upper-bellhart-connections.png)

### Checks

[![Checks for Upper Bellhart (Belltown_04)](../00-annotations/bellhart/upper-bellhart-checks.png)](../00-annotations/bellhart/upper-bellhart-checks.png)

### Scene

[![Scene for Upper Bellhart (Belltown_04)](../00-annotations/bellhart/upper-bellhart-scene.png)](../00-annotations/bellhart/upper-bellhart-scene.png)

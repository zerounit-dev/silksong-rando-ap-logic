# The Salty Shell Island (Bay_Island_Tavern)

**Game ID:** Bay_Island_Tavern

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Lower door | ✓ |
| S2 | upper door | ✓ |
| S3 | Crows nest | ✓ |
| S4 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D1 | door1 | Lower door | [The Salty Shell Tavern (Bay_Island_Tavern_Interior)](the-salty-shell-tavern.md) | L1 | none |  | Verified | ✓ |  |
| D2 | door2 | upper door | [The Salty Shell Tavern (Bay_Island_Tavern_Interior)](the-salty-shell-tavern.md) | L2 | none |  | Verified | ✓ |  |
| SUB | bot_sub | Lower door | [Seaswimmer Menu (Bay_Submersible)](../fast-travel/seaswimmer-menu.md) | SS | none |  | Verified | ✓ | represents both boatbug and submarine |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SS | Silk soar | upper door | Lower door | none |  | Verified | ✓ |  |
| SS | Silk soar | Lower door | upper door | Silk soar |  | Verified | ✓ |  |
| CN | Crows nest | upper door | Crows nest | Faydown cloak OR (( clawline right OR (dash right AND proficient movement)) AND cling grip left AND ( ledge grab right OR cling grip right )) |  | Verified | ✓ | some platforms break after 'Abersham the Insatiable' wish I think  I believe they reappear once the fight is over? |
| CN | Crows nest | Crows nest | upper door | None |  | Verified | ✓ |  |
| F | Fishin | Lower door | Fishing Spot 1 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Collectable Item Pickup Feather | upper door | invalid |  | Verified | collectible | ✓ | is this meant to be the boss drop cause if so thats in twin towers not here |
| 2 | Bugs Adrift Wish Promised | Crows nest | after Asked About Gramorga IN The Salty Shell Tavern |  | Verified | event | ✓ |  |
| 3 | Bugs Adrift Wish Granted | Crows nest | prereq Lightning Bulb IN Reelers Raft | TODO | Needs verification | event | ✓ | does the gauntlet or the lightning bulb grant the wish?  id haev to make a new save to check, someone else able to see? |
| 4 | Abersham the Insatiable Salty Shell Boss Fight | upper door | Combat Requirements | TODO | Needs verification | boss | ✓ | FSM Boolean flags: bayHugeGullChasedFromTavern |
| 5 | Fishing Spot 1 — Bay Tavern | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for The Salty Shell Island (Bay_Island_Tavern)](../00-annotations/undersea/the-salty-shell-island-connections.png)](../00-annotations/undersea/the-salty-shell-island-connections.png)

### Checks

[![Checks for The Salty Shell Island (Bay_Island_Tavern)](../00-annotations/undersea/the-salty-shell-island-checks.png)](../00-annotations/undersea/the-salty-shell-island-checks.png)

### Scene

[![Scene for The Salty Shell Island (Bay_Island_Tavern)](../00-annotations/undersea/the-salty-shell-island-scene.png)](../00-annotations/undersea/the-salty-shell-island-scene.png)

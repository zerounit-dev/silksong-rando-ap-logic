# Last Judge Arena (Coral_Judge_Arena)

**Game ID:** Coral_Judge_Arena

**Contributors:** skai

## Subrooms

No subrooms defined.

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | Left |  | [Pre Last Judge Room (Coral_32)](pre-last-judge-room.md) | R | Nothing |  | Verified | ✓ |  |
| R | Right |  | [Grand Bridge (Coral_10)](../grand-gate/grand-bridge.md) | L | defeat Boss: Last Judge |  | Verified | ✓ |  |
| FC | flea caravan |  | [Flea Caravan](../fast-travel/flea-caravan.md) | BS | after THE flea caravan move to blasted steps |  | Verified | ✓ |  |

## Subroom Connections

No subroom connections defined.

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Five Bellshrines Rung |  | get 5 bellshrines activated |  | Verified | event | ✓ |  |
| 2 | flea caravan move to fleatopia |  | after THE flea caravan move to blasted steps AND get 22 fleas AND after THE reached pale lake |  | Verified | event |  |  |
| 3 | Boss: Last Judge |  | prereq Five Bellshrines Rung AND (dash both OR Faydown) AND Combat Requirements |  | Verified | boss | ✓ | FSM Boolean flags: encounteredLastJudge, defeatedLastJudge, visitedCitadel, SeenLastJudgeGateOpen |

## Room Images

### Connections

[![Connections for Last Judge Arena (Coral_Judge_Arena)](../00-annotations/blasted-steps/last-judge-arena-connections.png)](../00-annotations/blasted-steps/last-judge-arena-connections.png)

### Checks

[![Checks for Last Judge Arena (Coral_Judge_Arena)](../00-annotations/blasted-steps/last-judge-arena-checks.png)](../00-annotations/blasted-steps/last-judge-arena-checks.png)

### Scene

[![Scene for Last Judge Arena (Coral_Judge_Arena)](../00-annotations/blasted-steps/last-judge-arena-scene.png)](../00-annotations/blasted-steps/last-judge-arena-scene.png)

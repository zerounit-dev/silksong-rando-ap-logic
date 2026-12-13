# Greymoor Craw Court (Room_CrowCourt_02)

**Game ID:** Room_CrowCourt_02

**Contributors:** Isssma

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | entrance | ✓ |
| S2 | left shaft | ✓ |
| S3 | the court | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T | top1 | entrance | [Greymoor Craw Nest (Room_CrowCourt)](greymoor-craw-nest.md) | b | cling grip either OR easy scuttlebrace |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D | drop | entrance | the court | none (just fall) |  | Verified | ✓ |  |
| D | drop | the court | entrance | defeat Crow Father AND silk soar |  | Verified | ✓ |  |
| MD | metal door | the court | left shaft | defeat Crow Father |  | Verified | ✓ |  |
| MD | metal door | left shaft | the court | defeat Crow Father |  | Verified | ✓ |  |
| W | wall | left shaft | entrance | clear wood wall |  | Verified | ✓ |  |
| W | wall | entrance | left shaft | clear wood wall |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | craw memento | the court | defeat Crow Father |  | Verified | collectible | ✓ |  |
| 2 | Greymoor - craw court rosary vault stash | left shaft | cling grip either OR (easy scuttlebrace AND (ledge grab right OR faydown cloak OR clawline right x 1 OR easy beast pogo)) |  | Verified | resource | ✓ |  |
| 3 | Greymoor - the other craw court rosary vault stash | left shaft | cling grip either OR (easy scuttlebrace AND (ledge grab right OR faydown cloak OR clawline right x 1 OR easy beast pogo)) |  | Verified | resource | ✓ |  |
| 4 | Greymoor - the final craw court rosary vault stash | left shaft | cling grip either OR (easy scuttlebrace AND (ledge grab right OR faydown cloak OR clawline right x 1 OR easy beast pogo)) |  | Verified | resource | ✓ |  |
| 5 | Crow bell | left shaft | cling grip either OR (easy scuttlebrace AND (ledge grab right OR faydown cloak OR clawline right x 1 OR easy beast pogo)) |  | Verified | collectible | ✓ |  |
| 6 | wood wall | left shaft | (break wall right OR break wall up) AND (cling grip either OR (easy scuttlebrace AND (ledge grab right OR faydown cloak OR clawline right x 1 OR easy beast pogo))) |  | Verified | blockade | ✓ |  |
| 7 | reconcile enemies |  |  |  | Needs verification |  |  |  |
| 8 | Crawfather | the court | Combat Requirements |  | Verified | boss | ✓ |  |
| 9 | Tallcraw Juror 1 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 10 | Squatcraw Juror 1 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 11 | Tallcraw Juror 2 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 12 | Tallcraw Juror 3 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 13 | Craw Juror 1 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 14 | Craw Juror 2 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 15 | Squatcraw Juror 2 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 16 | Squatcraw Juror 3 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 17 | Craw Juror 3 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 18 | Craw Juror 4 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 19 | Tallcraw Juror 4 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 20 | Squatcraw Juror 4 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 21 | Craw Juror 5 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |
| 22 | Craw Juror 6 | the court | nothing |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedCrowCourt |

## Room Images

### Connections

[![Connections for Greymoor Craw Court (Room_CrowCourt_02)](../00-annotations/greymoor/greymoor-craw-court-connections.png)](../00-annotations/greymoor/greymoor-craw-court-connections.png)

### Checks

[![Checks for Greymoor Craw Court (Room_CrowCourt_02)](../00-annotations/greymoor/greymoor-craw-court-checks.png)](../00-annotations/greymoor/greymoor-craw-court-checks.png)

### Scene

[![Scene for Greymoor Craw Court (Room_CrowCourt_02)](../00-annotations/greymoor/greymoor-craw-court-scene.png)](../00-annotations/greymoor/greymoor-craw-court-scene.png)

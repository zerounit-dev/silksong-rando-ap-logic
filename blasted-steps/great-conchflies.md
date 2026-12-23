# Great Conchflies (Coral_11)

**Game ID:** Coral_11

**Contributors:** skai, MayaXTG

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Right | ✓ |
| S2 | Platforms | ✓ |
| S3 | Arena | ✓ |
| S4 | LeftDoor | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | Right | Right | [Blasted Steps Wide Long Vertical (Coral_03)](blasted-steps-wide-long-vertical.md) | ML | Nothing |  | Verified | ✓ |  |
| L | Left | LeftDoor | [Horizontal Room with Sand Pit (Coral_11b)](horizontal-room-with-sand-pit.md) | R | Nothing |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RP | RightPlatforms | Right | Platforms | run OR ((dash left OR flea brew) AND ledge grab left) OR faydown cloak OR clawline left x 1 OR sharpdart x 1 OR medium pogo off driznit |  | Verified | ✓ |  |
| RP | RightPlatforms | Platforms | Right | dash right OR faydown cloak OR clawline right x 1 OR sharpdart x 1 OR medium pogo off driznit |  | Verified | ✓ |  |
| PA | PlatformsArena | Platforms | Arena | run OR dash left OR faydown cloak OR clawline left x 1 OR sharpdart x 1 OR medium pogo off driznit |  | Verified | ✓ |  |
| PA | PlatformsArena | Arena | Platforms | (run OR dash right OR faydown cloak OR clawline right x 1 OR sharpdart x 1) AND defeat Boss: Great Conchflies |  | Verified | ✓ |  |
| LA | LeftArena | LeftDoor | Arena | Nothing |  | Verified | ✓ |  |
| LA | LeftArena | Arena | LeftDoor | defeat Boss: Great Conchflies |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Boss: Great Conchflies | Arena | Normal World AND Combat Requirements |  | Verified | boss | ✓ |  |
| 2 | Coral Conch Driller Giant 1 | Arena | prereq Boss: Great Conchflies |  | Verified | miniboss | ✓ | FSM Boolean flags: defeatedCoralDrillers, encounteredCoralDrillers |
| 3 | Coral Conch Driller Giant 2 | Arena | prereq Boss: Great Conchflies |  | Verified | miniboss | ✓ | FSM Boolean flags: defeatedCoralDrillers, encounteredCoralDrillers |
| 4 | Driznit 1 | Platforms | ledge grab right OR faydown cloak OR medium pogo off driznit OR silk soar |  | Verified | enemy | ✓ | upper ceiling spawn |
| 5 | Driznit 2 | Platforms | Normal World |  | Verified | enemy | ✓ |  |
| 6 | Driznit 3 | Platforms | Thread World |  | Verified | enemy | ✓ |  |
| 7 | Void Mass 1 | Arena | Thread World |  | Verified | enemy | ✓ |  |
| 8 | Driznarga 1 | Arena | Can Miss |  | Verified | enemy | ✓ | despawns after defeating the void mass |
| 9 | Sandcarver 1 | LeftDoor | Combat requirements |  | Verified | enemy |  |  |
| 10 | Sandcarver 2 | Platforms | Combat requirements |  | Verified | enemy |  |  |
| 11 | Sandcarver 3 | Right | Combat requirements |  | Verified | enemy |  |  |

## Room Images

### Connections

[![Connections for Great Conchflies (Coral_11)](../00-annotations/blasted-steps/great-conchflies-connections.png)](../00-annotations/blasted-steps/great-conchflies-connections.png)

### Checks

[![Checks for Great Conchflies (Coral_11)](../00-annotations/blasted-steps/great-conchflies-checks.png)](../00-annotations/blasted-steps/great-conchflies-checks.png)

### Scene

[![Scene for Great Conchflies (Coral_11)](../00-annotations/blasted-steps/great-conchflies-scene.png)](../00-annotations/blasted-steps/great-conchflies-scene.png)

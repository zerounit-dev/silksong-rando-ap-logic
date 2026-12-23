# Deep Docks Forebrothers (Dock_09)

**Game ID:** Dock_09

**Contributors:** herounit,Rebel, Gallos

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | right area | ✓ |
| S2 | boss area | ✓ |
| S3 | left area | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | right area | [Deep Docks Chains West (Dock_02)](deep-docks-chains-west.md) | LL | none |  | Verified | ✓ |  |
| L | left1 | left area | [Deep Docks Lower East Shaft (Dock_15)](deep-docks-lower-east-shaft.md) | UR | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RB | right boss entrance | right area | boss area | none (starts fight) |  | Verified | ✓ |  |
| RB | right boss entrance | boss area | right area | defeat forebrothers boss fight AND (Cling Grip either OR Faydown Cloak OR Silk Soar OR (easy scuttlebrace AND (easy shaman pogo OR hard flea brew stall OR (easy beast crest heal stall AND easy [flea brew,parry,thread storm,flintslate,rune rage,pale nails] stall)))) |  | Verified | ✓ |  |
| LB | left boss entrance | left area | boss area | defeat forebrothers boss fight |  | Verified | ✓ |  |
| LB | left boss entrance | boss area | left area | defeat forebrothers boss fight |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | forebrothers boss fight | boss area | Combat Requirements |  | Verified | boss | ✓ |  |
| 2 | Dock Guard Thrower 1 | boss area | none |  | Verified | miniboss | ✓ | last to spawn  FSM Boolean flags: defeatedDockForemen, encounteredDockForemen |
| 3 | Dock Guard Slasher 1 | boss area | none |  | Verified | miniboss | ✓ | first to spawn  FSM Boolean flags: defeatedDockForemen, encounteredDockForemen |
| 4 | Flintstone Flyer 1 | boss area | none |  | Verified | enemy | ✓ | second to spawn  FSM Boolean flags: defeatedDockForemen, encounteredDockForemen |
| 5 | Smokerock Sifter 1 | boss area | none |  | Verified | enemy | ✓ | third to spawn  FSM Boolean flags: defeatedDockForemen, encounteredDockForemen |
| 6 | Flintstone Flyer 2 | boss area | none |  | Verified | enemy | ✓ | fourth to spawn  FSM Boolean flags: defeatedDockForemen, encounteredDockForemen |
| 7 | Flintstone Flyer 3 | boss area | none |  | Verified | enemy | ✓ | disappears upon engaging boss fight  FSM Boolean flags: defeatedDockForemen, encounteredDockForemen |
| 8 | Smelt Shoveller 1 | boss area | none |  | Verified | enemy | ✓ | disappears upon engaging boss fight  FSM Boolean flags: defeatedDockForemen, encounteredDockForemen |

## Room Images

### Connections

[![Connections for Deep Docks Forebrothers (Dock_09)](../00-annotations/deep-docks/deep-docks-forebrothers-connections.png)](../00-annotations/deep-docks/deep-docks-forebrothers-connections.png)

### Checks

[![Checks for Deep Docks Forebrothers (Dock_09)](../00-annotations/deep-docks/deep-docks-forebrothers-checks.png)](../00-annotations/deep-docks/deep-docks-forebrothers-checks.png)

### Scene

[![Scene for Deep Docks Forebrothers (Dock_09)](../00-annotations/deep-docks/deep-docks-forebrothers-scene.png)](../00-annotations/deep-docks/deep-docks-forebrothers-scene.png)

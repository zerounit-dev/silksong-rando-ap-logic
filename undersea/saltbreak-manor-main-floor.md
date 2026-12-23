# Saltbreak Manor Main Floor (Bay_Mansion_Interior_top)

**Game ID:** Bay_Mansion_Interior_top

**Contributors:** Pilky

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | floor | ✓ |
| S2 | left ledge | ✓ |
| S3 | right ledge | ✓ |
| S4 | top | ✓ |
| S5 | bedroom | ✓ |
| S6 | paintroom | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T | top1 | top | [Saltbreak Manor Island (Bay_Mansion)](saltbreak-manor-island.md) | B | cling grip either OR faydown OR silk soar OR easy [shaman,architect,seafarer] pogo OR easy beast charge OR ((easy bind stall OR easy [rune rage,parry,thread storm,pale nails] stall) AND easy beast pogo) OR easy [flea brew,plasmium,voltvessels,delvers drill] stall |  | Verified | ✓ |  |
| L1 | left1 | paintroom | [Saltbreak Manor Island (Bay_Mansion)](saltbreak-manor-island.md) | R1 | none |  | Verified | ✓ |  |
| L2 | left2 | floor | [Saltbreak Manor Island (Bay_Mansion)](saltbreak-manor-island.md) | R2 | none |  | Verified | ✓ |  |
| R | right1 | floor | [Saltbreak Manor Island (Bay_Mansion)](saltbreak-manor-island.md) | L | none |  | Verified | ✓ |  |
| B | bot1 | floor | [Saltbreak Manor Museum (Bay_Mansion_Interior)](saltbreak-manor-museum.md) | T | activate bench shortcut IN saltbreak manor museum |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UR | up right | floor | right ledge | silk soar OR faydown |  | Verified | ✓ |  |
| UR | up right | right ledge | floor | none |  | Verified | ✓ |  |
| UL | up left | floor | left ledge | silk soar OR faydown |  | Verified | ✓ |  |
| UL | up left | left ledge | floor | none |  | Verified | ✓ |  |
| TL | top left | left ledge | top | silk soar OR (faydown AND (cling grip either OR ledge grab right OR medium shaman pogo OR easy scuttlebrace OR hard beast charge OR (easy beast bind stall AND medium beast pogo) OR medium beast bind stall))  OR (medium beast bind stall AND cling grip either) |  | Verified | ✓ |  |
| TL | top left | top | left ledge | none |  | Verified | ✓ |  |
| TR | top right | right ledge | top | silk soar OR (faydown AND (cling grip either OR ledge grab left OR medium shaman pogo OR easy scuttlebrace OR hard beast charge OR (easy beast bind stall AND medium beast pogo) OR medium beast bind stall))  OR (medium beast bind stall AND cling grip either) |  | Verified | ✓ |  |
| TR | top right | top | right ledge | none |  | Verified | ✓ |  |
| BE | bed door | right ledge | bedroom | clear bedroom door |  | Verified | ✓ |  |
| BE | bed door | bedroom | right ledge | clear bedroom door |  | Verified | ✓ |  |
| PE | paint door | left ledge | paintroom | activate paintroom door switch |  | Verified | ✓ |  |
| PE | paint door | paintroom | left ledge | activate paintroom door switch |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Collectable Item Pickup (1) | bedroom | none |  | Verified | collectible | ✓ | Lifeblood Lure |
| 2 | Collectable Item Pickup (2) No Plasmium | bedroom | Invalid ( invalid till someone figures out what this is ) | TODO |  |  | ✓ | not sure what this is? |
| 3 | Saltbreak Manor Bench | floor | none |  | Verified | bench | ✓ |  |
| 4 | bedroom door | right ledge | unlock bedroom lock |  | Verified | blockade | ✓ |  |
| 5 | bedroom lock | right ledge | have Bedchamber Key |  | Verified | lock | ✓ |  |
| 6 | paintroom door switch | paintroom | none |  | Verified | switch | ✓ |  |

## Room Images

### Connections

[![Connections for Saltbreak Manor Main Floor (Bay_Mansion_Interior_top)](../00-annotations/undersea/saltbreak-manor-main-floor-connections.png)](../00-annotations/undersea/saltbreak-manor-main-floor-connections.png)

### Checks

[![Checks for Saltbreak Manor Main Floor (Bay_Mansion_Interior_top)](../00-annotations/undersea/saltbreak-manor-main-floor-checks.png)](../00-annotations/undersea/saltbreak-manor-main-floor-checks.png)

### Scene

[![Scene for Saltbreak Manor Main Floor (Bay_Mansion_Interior_top)](../00-annotations/undersea/saltbreak-manor-main-floor-scene.png)](../00-annotations/undersea/saltbreak-manor-main-floor-scene.png)

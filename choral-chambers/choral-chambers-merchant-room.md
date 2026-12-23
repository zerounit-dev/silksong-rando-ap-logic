# Choral Chambers Merchant Room (Song_07)

**Game ID:** Song_07

**Contributors:** samupo, Gallos

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | The Rescue | ✓ |
| S2 | The Secret | ✓ |
| S3 | Fishing spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | The Rescue | [Choral Chambers Eastern Shaft (Song_05)](choral-chambers-eastern-shaft.md) | L2 | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SP | secret passage | The Rescue | The Secret | cling grip left OR (faydown AND (cling grip right OR easy scuttlebrace)) |  | Verified | ✓ |  |
| GF | Gone fishing | The Rescue | Fishing spot 1 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Choral Chambers - Merchant's prized necklace | The Secret | none |  | Verified | collectible | ✓ | rosary necklace |
| 2 | Choral Chambers - Merchant's funds | The Secret | none |  | Verified | collectible | ✓ | rosary cache |
| 3 | The Wandering Merchant Wish Granted | The Rescue | complete THE The Wandering Merchant Wish Promised |  | Verified | event |  |  |
| 4 | Merchant room - Second Sentinel Encounter | The Rescue | Act 3  AND complete THE Second Sentinel Activation AND complete The Wandering Merchant Wish Granted |  | Verified | event | ✓ | per the wiki |
| 5 | Choristor 1 | The Rescue | prereq THE The Wandering Merchant Wish Promised |  | Verified | enemy | ✓ | Spawn conditions: Save City Merchant accepted=true, Save City Merchant completed=false |
| 6 | Envoy 1 | The Rescue | prereq THE The Wandering Merchant Wish Promised |  | Verified | enemy | ✓ | Spawn conditions: Save City Merchant accepted=true, Save City Merchant completed=false |
| 7 | Fishing Spot 1 — Citadel Junk Only | The Secret | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Choral Chambers Merchant Room (Song_07)](../00-annotations/choral-chambers/choral-chambers-merchant-room-connections.png)](../00-annotations/choral-chambers/choral-chambers-merchant-room-connections.png)

### Checks

[![Checks for Choral Chambers Merchant Room (Song_07)](../00-annotations/choral-chambers/choral-chambers-merchant-room-checks.png)](../00-annotations/choral-chambers/choral-chambers-merchant-room-checks.png)

### Scene

[![Scene for Choral Chambers Merchant Room (Song_07)](../00-annotations/choral-chambers/choral-chambers-merchant-room-scene.png)](../00-annotations/choral-chambers/choral-chambers-merchant-room-scene.png)

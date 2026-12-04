# Vaults & Bellway Cauldron Entrance (Library_11)

**Game ID:** Library_11

**Contributors:** Rebel, Cry

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Elevator Shaft | ✓ |
| S2 | Bottom Exit | ✓ |
| S3 | Side Shaft Bottom Exit | ✓ |
| S4 | Side Shaft Top Exit | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TL | Top Left | Elevator Shaft | [Trobbio (Library_13)](../whispering-vaults/trobbio.md) | BR | Nothing. |  | Verified | ✓ |  |
| HL | High Left | Side Shaft Top Exit | [Grand Bellway (Bellway_City)](../choral-chambers/grand-bellway.md) | R | Nothing. |  | Verified | ✓ |  |
| LR | Low Right | Bottom Exit | [Underworks Exhaust Organ Transit (Library_12)](underworks-exhaust-organ-transit.md) | LL | Nothing. |  | Verified | ✓ |  |
| LL | Low Left | Elevator Shaft | [Underworks Silk Spool (Library_11b)](underworks-silk-spool.md) | R | Activate Underworks Elevator Door Switch |  | Verified | ✓ |  |
| UR | Upper Right | Side Shaft Bottom Exit | [Underworks Exhaust Organ Transit (Library_12)](underworks-exhaust-organ-transit.md) | UL | Nothing. |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SST | Side Shaft Traversal | Side Shaft Bottom Exit | Side Shaft Top Exit | Cling Grip Both  OR (Cling Grip Either AND (Faydown Cloak OR Spike Pogo)) OR (Spike Pogo AND ((Easy Scuttlebrace AND Faydown Cloak) OR (Medium Scuttlebrace AND (Medium Hunter Pogo OR Medium [Witch, Architect] Pogo OR Easy [Shaman, Reaper, Wanderer, Beast] Pogo)))) |  | Verified | ✓ |  |
| SST | Side Shaft Traversal | Side Shaft Top Exit | Side Shaft Bottom Exit | Nothing. (Fall) |  | Verified | ✓ |  |
| MST | Main Shaft Traversal | Elevator Shaft | Bottom Exit | Spike Pogo OR (Cling Grip Both AND Dash Right AND Easy Naked POgo) |  | Verified | ✓ |  |
| MST | Main Shaft Traversal | Bottom Exit | Elevator Shaft | Spike Pogo AND (Cling Grip Left OR (Faydown Cloak AND (Cling Grip Right OR Easy Scuttlebrace OR Easy [Shaman, Architect, Reaper, Beast] Pogo)) OR (Medium Scuttlebrace AND (Dash Right OR Drifter's Cloak))) | TODO | Verified | ✓ | requires the elevator be moved up, but seeing as its a permanently available toggle i dont think i need to state that - Rebel  Wanted to verify on Elevator state and how it effects reqs. Lever is resuable infinitely upon first activation but there is no way to reach it from the bottom subroom if it is currently in "Down" position. Might if possible make it default to up position on room refresh? (Shaft bottom switch can always bring it down).- Cry 12/2 |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Underworks Elevator Door Switch | Elevator Shaft | Flip Switch Left |  | Verified | switch | ✓ |  |

## Notes

Side Shaft and Elevator Shaft do not connect.

## Room Images

### Connections

[![Connections for Vaults & Bellway Cauldron Entrance (Library_11)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-connections.png)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-connections.png)

### Checks

[![Checks for Vaults & Bellway Cauldron Entrance (Library_11)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-checks.png)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-checks.png)

### Scene

[![Scene for Vaults & Bellway Cauldron Entrance (Library_11)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-scene.png)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-scene.png)

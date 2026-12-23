# Vaults & Bellway Cauldron Entrance (Library_11)

**Game ID:** Library_11

**Contributors:** Rebel, Cry, hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Elevator Shaft | ✓ |
| S2 | Bottom Exit | ✓ |
| S3 | Side Shaft Bottom Exit | ✓ |
| S4 | Side Shaft Top Exit | ✓ |
| S5 | Elevator Shaft Entrance | ✓ |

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
| SST | Side Shaft Traversal | Side Shaft Bottom Exit | Side Shaft Top Exit | Cling Grip Both  OR (Cling Grip Left AND (Faydown Cloak OR Medium beast pogo)) OR (Spike Pogo AND ((Easy Scuttlebrace AND Faydown Cloak) OR (Hard Scuttlebrace AND (Medium Hunter Pogo OR Medium [Witch, Architect, Seafarer] Pogo OR Easy [Shaman, Reaper, Wanderer, Beast] Pogo)))) |  | Verified | ✓ |  |
| SST | Side Shaft Traversal | Side Shaft Top Exit | Side Shaft Bottom Exit | Nothing. (Fall) |  | Verified | ✓ |  |
| MST | Main Shaft Traversal | Elevator Shaft | Bottom Exit | Spike Pogo OR (Cling Grip Right AND Dash Right AND (Cling Grip Left OR Proficient Movement) AND Easy Naked Pogo) |  | Verified | ✓ |  |
| MST | Main Shaft Traversal | Bottom Exit | Elevator Shaft | Spike Pogo AND (Cling Grip Left OR (Faydown Cloak AND (Cling Grip Right OR Easy Scuttlebrace OR Easy [Shaman, Seafarer, Architect, Reaper, Beast] Pogo)) OR (Medium Scuttlebrace AND (Clawline Right OR Drifter's Cloak OR (Proficient Movement AND Dash Right) OR Medium Beast Pogo)) OR Easy Shaman Scuttle Slide) |  | Verified | ✓ | requires the elevator be moved up, but seeing as its a permanently available toggle i dont think i need to state that - Rebel |
| SD | Shaft Descent | Elevator Shaft Entrance | Elevator Shaft | Activate Bellway Elevator Lever |  | Verified | ✓ |  |
| SD | Shaft Descent | Elevator Shaft | Elevator Shaft Entrance | Activate Bellway Elevator Lever OR (Activate Elevator Call Button AND (Cling Grip Left OR Silk Soar OR (Faydown Cloak AND (Cling Grip Right OR Easy Scuttlebrace)))) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Underworks Elevator Door Switch | Elevator Shaft | Flip Switch Left |  | Verified | switch | ✓ |  |
| 2 | Bellway Elevator Lever | Elevator Shaft Entrance | Flip Switch Either |  | Verified | switch | ✓ |  |
| 3 | Elevator Call Button | Elevator Shaft | none (stand on) |  | Verified | switch | ✓ | Re-usable lever to send the elevator up or down the shaft. |

## Notes

Side Shaft and Elevator Shaft do not connect.

## Room Images

### Connections

[![Connections for Vaults & Bellway Cauldron Entrance (Library_11)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-connections.png)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-connections.png)

### Checks

[![Checks for Vaults & Bellway Cauldron Entrance (Library_11)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-checks.png)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-checks.png)

### Scene

[![Scene for Vaults & Bellway Cauldron Entrance (Library_11)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-scene.png)](../00-annotations/underworks/vaults-bellway-cauldron-entrance-scene.png)

# Underworks Silk Spool (Library_11b)

**Game ID:** Library_11b

**Contributors:** Rebel, Cry, Moriko

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Upper Right | ✓ |
| S2 | Shell Shard Alcove #1 | ✓ |
| S3 | Shell Shard Alcove #2 | ✓ |
| S4 | Upper Left | ✓ |
| S5 | Spool Quarry | ✓ |
| S6 | Silk Spool | ✓ |
| S7 | Quarry Entrance | ✓ |
| S8 | Quarry Pit Mouth | ✓ |
| S9 | Lifted Grates | ✓ |
| S10 | Quarry Shard Pulley | ✓ |
| S11 | Quarry Shard Container | ✓ |
| S12 | Shard Container Ledge | ✓ |
| S13 | Alcove Spike Pit | ✓ |

- **Spool Quarry:** Formerly Bottom

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left3 | Upper Left | [Underworks Twelfth Architect (Under_17)](underworks-twelfth-architect.md) | FR | Nothing. |  | Verified | ✓ |  |
| R | right1 | Upper Right | [Vaults & Bellway Cauldron Entrance (Library_11)](vaults-bellway-cauldron-entrance.md) | LL | Nothing. |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RL | Right-Left | Lifted Grates | Upper Left | Sprint  OR Dash Left OR Faydown Cloak  OR Drifter's Cloak  OR Silk Soar  OR Clawline Left OR Sharpdart  OR Easy Scuttlebrace  OR Easy [Beast, Architect, Shaman, Hunter, Reaper, Hunter] Pogo  OR Easy [Reaper, Beast, Wanderer, Witch, Architect] Charge  OR Flea Brew  OR Easy [Plasmium, Flintslate, Voltvessels] Stall |  | Verified | ✓ |  |
| RL | Right-Left | Upper Left | Lifted Grates | Run  OR (Ledge Grab Right AND (Easy [Hunter, Architect, Shaman] Pogo OR Architect Slash Right OR Easy [Plasmium, Voltvessels] Stall)) OR Easy [Beast, Architect] Needle Strike OR Easy Beast Pogo OR (Proficient Movement AND Cling Grip Left AND (Architect Slash Right OR Easy [Architect, Shaman] Pogo OR Easy Wanderer Needle Strike OR Easy [Plasmium, Voltvessels] Stall OR Medium [Thread Storm, Rune Rage, Air Bind] Stall)) OR Clawline Right OR Flea Brew OR Sharp Dart  OR Dash Right |  | Verified | ✓ |  |
| CS1 | Collect Shards #1 | Alcove Spike Pit | Shell Shard Alcove #1 | Spike Pogo AND ((Faydown Cloak AND (Easy [Reaper, Architect, Shaman, Beast] Pogo OR Cling Grip Right OR Easy Scuttlebrace OR Ledge Grab Right)) OR (Cling Grip Right AND (Easy [Architect, Shaman, Beast, Reaper] Pogo OR Hard [Hunter, Wanderer] Pogo OR Dash Right OR Sharpdart OR Clawline Either))) |  | Verified | ✓ |  |
| CS1 | Collect Shards #1 | Shell Shard Alcove #1 | Alcove Spike Pit | Spike Pogo |  | Verified | ✓ |  |
| CS2 | Collect Shards #2 | Upper Left | Shell Shard Alcove #2 | Nothing. (Fall) |  | Verified | ✓ |  |
| CS2 | Collect Shards #2 | Shell Shard Alcove #2 | Upper Left | Ledge Grab Right  OR Cling Grip Either  OR Easy Scuttlebrace  OR Faydown Cloak  OR Silk Soar |  | Verified | ✓ |  |
| CSS | Collect Silk Spool | Spool Quarry | Silk Spool | Activate Underworks Silk Spool Wall |  | Verified | ✓ |  |
| CSS | Collect Silk Spool | Silk Spool | Spool Quarry | Nothing. |  | Verified | ✓ |  |
| C | Climb | Quarry Entrance | Spool Quarry | Nothing. (Fall) |  | Verified | ✓ |  |
| C | Climb | Spool Quarry | Quarry Entrance | Cling Grip Left OR (Easy Scuttlebrace AND Faydown Cloak) OR (Proficient Movement AND Elite Ball Knowledge AND Dash Left AND Medium Scuttlebrace) OR (Cling Grip Right AND Faydown Cloak) OR (Silk Soar AND Magma Bell) |  | Verified | ✓ | EBK Dash marks the usage of a Stepjump - Cry 12/1 |
| BR | Bottom-Right | Shard Container Ledge | Quarry Pit Mouth | Nothing (Fall) |  | Verified | ✓ |  |
| BR | Bottom-Right | Quarry Pit Mouth | Shard Container Ledge | Spike Pogo AND (Ledge Grab Right  OR Cling Grip Right  OR Faydown Cloak OR (Proficient Movement AND Ledge Grab Left AND (Dash Left OR Clawline Left OR Sharpdart))) |  | Verified | ✓ | wack. |
| OTP | Out the Pit | Quarry Entrance | Quarry Pit Mouth | Cling Grip Either  OR Silk Soar OR (Medium Scuttlebrace AND Spike Pogo) OR (Easy Scuttlebrace AND Faydown Cloak) OR (Faydown Cloak AND (Easy Shaman Pogo OR (Proficient Movement AND Easy Beast Pogo) OR (Elite Ball Knowledge AND Dash Right AND Medium [Architect, Reaper] Pogo))) |  | Verified | ✓ |  |
| OTP | Out the Pit | Quarry Pit Mouth | Quarry Entrance | Nothing. (Falling) |  | Verified | ✓ |  |
| QCC | Quarry Cont. Climb | Quarry Shard Container | Upper Right | (Spike Pogo AND (Faydown Cloak OR Cling Grip Either OR (Ledge Grab Right AND Easy [Hunter, Beast, Reaper, Shaman, Witch, Architect] Pogo) OR Easy Scuttlebrace)) |  | Verified | ✓ |  |
| QCC | Quarry Cont. Climb | Upper Right | Quarry Shard Container | Nothing. (Falling) |  | Verified | ✓ |  |
| RSP | Right to Shard Pulley | Upper Right | Quarry Shard Pulley | Dash Left OR Cling Grip Left OR Drifter's Cloak OR Clawline Left OR Sharpdart OR (Run AND (Proficient Movement OR Ledge Grab Left)) OR Easy [Beast, Architect] Pogo OR ((Flea Brew OR Easy Hunter Pogo) AND Ledge Grab Left) OR (Flea Brew AND Easy Flea Brew Stall AND Ledge Grab Left) OR Easy [Voltvessels, Plasmium] Stall x 2 |  | Verified | ✓ |  |
| RSP | Right to Shard Pulley | Quarry Shard Pulley | Upper Right | Faydown Cloak OR (Cling Grip Right AND (Easy Hunter Pogo  OR Run  OR Drifter's Cloak OR Dash Right OR Clawline Right OR Flea Brew  OR Easy [Plasmium, Voltvessels, Air Bind] Stall)) |  | Verified | ✓ |  |
| UTL | Up the Ledge | Shard Container Ledge | Quarry Shard Container | Cling Grip Right  OR Ledge Grab Right OR Silk Soar OR Faydown Cloak OR Easy Shaman Pogo OR Easy Beast Needle Strike |  | Verified | ✓ |  |
| UTL | Up the Ledge | Quarry Shard Container | Shard Container Ledge | Nothing. (Falling) |  | Verified | ✓ |  |
| OTC | Off the Container | Quarry Shard Container | Quarry Shard Pulley | Cling Grip Left OR Easy Scuttlebrace OR (Faydown Cloak AND (Ledge Grab Left OR Easy Shaman Pogo)) |  | Verified | ✓ |  |
| OTC | Off the Container | Quarry Shard Pulley | Quarry Shard Container | Nothing. (Falling) |  | Verified | ✓ |  |
| GTS | Grating the Shards | Lifted Grates | Shard Container Ledge | Nothing. (Jump) |  | Verified | ✓ |  |
| GTS | Grating the Shards | Shard Container Ledge | Lifted Grates | Nothing. (Jump) |  | Verified | ✓ |  |
| PTA | Pulley to Alcove | Quarry Shard Pulley | Alcove Spike Pit | Clawline Left x 2 OR (Run AND (Drifter's Cloak OR (Proficient Movement AND Faydown Cloak)  OR Easy Beast Pogo OR (Dash Left AND (Medium Reaper Pogo OR Hard Shaman Pogo OR (Easy Architect Needle Strike AND Easy Architect Pogo))))) OR (Sharpdart AND (Drifter's Cloak OR Run OR Faydown Cloak)) |  | Verified | ✓ | Redundant return connection, seperate exit connection covers. |
| AD | Alcove Drop | Alcove Spike Pit | Lifted Grates | Nothing (Falling.) |  | Verified | ✓ |  |
| AD | Alcove Drop | Lifted Grates | Alcove Spike Pit | Spike Pogo AND ((Faydown Cloak AND Clawline Left x 2) OR (Medium Pogo Off [Underloft, Underpoke] AND Clawline Both x 3) OR Silk Soar) |  | Verified | ✓ |  |
| LTQ | Left to Quarry | Upper Left | Quarry Pit Mouth | Nothing. (Jump or Falling) |  | Verified | ✓ |  |
| LTQ | Left to Quarry | Quarry Pit Mouth | Upper Left | Spike Pogo  OR Run  OR Clawline Left OR Sharpdart OR Faydown OR Easy Naked Pogo OR Silk Soar |  | Verified | ✓ |  |
| OTG | Off the Grates | Lifted Grates | Quarry Shard Pulley | Silk Soar OR ((Cling Grip Right OR Medium Scuttlebrace) AND (Medium Pogo Off [Underloft, Underpoke] OR Faydown Cloak)) |  | Verified | ✓ |  |
| OTG | Off the Grates | Quarry Shard Pulley | Lifted Grates | Nothing. (Falling) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Underworks: Shell Shard Rock #3 | Shell Shard Alcove #1 | Nothing. |  | Verified | collectible | ✓ |  |
| 2 | Underworks: Shell Shard Rock #4 | Shell Shard Alcove #1 | Nothing. |  | Verified | collectible | ✓ | Changed from 2 |
| 3 | Underworks: Shell Shard Rock #5 | Shell Shard Alcove #1 | Nothing. |  | Verified | collectible | ✓ | Changed from 2 |
| 4 | Underworks: Shell Shard Rock #6 | Shell Shard Alcove #1 | Nothing. |  | Verified | collectible | ✓ |  |
| 5 | Underworks: Shell Shard Cache #2 | Shell Shard Alcove #2 | Nothing. |  | Verified | collectible | ✓ | Changed from 1 |
| 6 | Underworks: Shell Shard Cache #3 | Shell Shard Alcove #2 | Nothing. |  | Verified | collectible | ✓ | Changed from 1 |
| 7 | Underworks: Silk Spool Fragment #1 | Silk Spool | Nothing. |  | Verified | collectible | ✓ |  |
| 8 | Underworks Silk Spool Wall | Spool Quarry | Break Wall Left |  | Verified | blockade | ✓ | Fixed subroom assignment - Morch |
| 9 | Underloft 1 | Spool Quarry | nada |  | Verified | enemy | ✓ |  |
| 10 | Underloft 2 | Quarry Shard Pulley | free |  | Verified | enemy | ✓ |  |
| 11 | Underpoke 1 | Upper Left | nothing |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Underworks Silk Spool (Library_11b)](../00-annotations/underworks/underworks-silk-spool-connections.png)](../00-annotations/underworks/underworks-silk-spool-connections.png)

### Checks

[![Checks for Underworks Silk Spool (Library_11b)](../00-annotations/underworks/underworks-silk-spool-checks.png)](../00-annotations/underworks/underworks-silk-spool-checks.png)

### Scene

[![Scene for Underworks Silk Spool (Library_11b)](../00-annotations/underworks/underworks-silk-spool-scene.png)](../00-annotations/underworks/underworks-silk-spool-scene.png)

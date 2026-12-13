# Underworks Exhaust Organ Transit (Library_12)

**Game ID:** Library_12

**Contributors:** Rebel, Cry, hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Shell Shard Cache #1 | ✓ |
| S2 | Shell Shard Cache #2 | ✓ |
| S3 | Shell Bundle Pickup | ✓ |
| S4 | Exhaust Organ Elevator | ✓ |
| S5 | Far Right | ✓ |
| S6 | Lower Left | ✓ |
| S7 | Upper Left | ✓ |
| S8 | Center | ✓ |
| S9 | Central Attic | ✓ |
| S10 | Lower Left Wall | ✓ |
| S11 | Lower Left Shelves | ✓ |
| S12 | Pocket of Spikes | ✓ |
| S13 | Center Spike Bend | ✓ |
| S14 | Spike Stairs | ✓ |
| S15 | Spike Pogos Will Work | ✓ |
| S16 | Path to Organ Maze | ✓ |
| S17 | Lower Organ Crawlspace | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UL | Upper Left | Upper Left | [Vaults & Bellway Cauldron Entrance (Library_11)](vaults-bellway-cauldron-entrance.md) | UR | Nothing. |  | Verified | ✓ |  |
| LL | Lower Left | Lower Left | [Vaults & Bellway Cauldron Entrance (Library_11)](vaults-bellway-cauldron-entrance.md) | LR | Nothing. |  | Verified | ✓ |  |
| EV | Elevator | Exhaust Organ Elevator | [Exhaust Organ Interior (Organ_01)](../bilewater/exhaust-organ-interior.md) | UE | Nothing. |  | Verified | ✓ |  |
| R | Right | Far Right | [Underworks Below Vaultkeeper (Library_12b)](underworks-below-vaultkeeper.md) | L | Nothing. |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SB | Collect Shell Bundle | Far Right | Shell Bundle Pickup | Nothing. (Fall) |  | Verified | ✓ |  |
| SB | Collect Shell Bundle | Shell Bundle Pickup | Far Right | Silk Soar OR (Easy Scuttlebrace AND Spike Pogo) OR (Cling Grip Either AND (Spike Pogo OR Faydown Cloak OR Drifter's Cloak OR Sharp Dart)) OR (Cling Grip Right AND Dash Right) |  | Verified | ✓ |  |
| SPR | Spikes Point Right | Spike Pogos Will Work | Far Right | Spike Pogo  OR Sprint  OR Dash Right  OR Faydown Cloak  OR Drifter's Cloak  OR Clawline Right  OR Sharp Dart OR Easy Naked Pogo |  | Verified | ✓ |  |
| SPR | Spikes Point Right | Far Right | Spike Pogos Will Work | Spike Pogo  OR Sprint  OR Dash Left OR Faydown Cloak  OR Drifter's Cloak  OR Clawline Left OR Sharp Dart |  | Verified | ✓ |  |
| CL | Center-Low | Lower Left Shelves | Center | Silk Soar OR Cling Grip Right OR Easy Scuttlebrace OR (Faydown Cloak AND ((Elite Ball Knowledge AND Dash Right) OR Ledge Grab Right OR Medium [Flea Brew, Rune Rage, Thread Storm] Stall)) |  | Verified | ✓ |  |
| CL | Center-Low | Center | Lower Left Shelves | Silk Soar OR Faydown Cloak |  | Verified | ✓ |  |
| SP | Shard Pillars Center | Center Spike Bend | Lower Left Shelves | Nothing. (Fall) |  | Verified | ✓ |  |
| SP | Shard Pillars Center | Lower Left Shelves | Center Spike Bend | Cling Grip Both  OR Easy Scuttlebrace OR Clawline Right OR Easy Beast Pogo OR Easy [Beast, Architect] Needle Strike OR (Cling Grip Left AND (Easy [Hunter, Architect] Pogo OR (Easy Shaman Pogo AND Ledge Grab Right))) |  | Verified | ✓ |  |
| SPL | Shard Pillars Left | Lower Left | Shell Shard Cache #2 | Spike Pogo |  | Verified | ✓ |  |
| SPL | Shard Pillars Left | Shell Shard Cache #2 | Lower Left | Spike Pogo |  | Verified | ✓ |  |
| ET | Elevator Transit | Shell Shard Cache #1 | Exhaust Organ Elevator | Activate Underworks Exhaust Organ Lever |  | Verified | ✓ | please verify subroom connections are correct - hero, 11/29 Verified and corrected. - Cry 12/5 |
| ET | Elevator Transit | Exhaust Organ Elevator | Shell Shard Cache #1 | Activate Underworks Exhaust Organ Lever |  | Verified | ✓ | please verify subroom connections are correct - hero, 11/29 Verified and corrected. - Cry 12/5 |
| SSR | Shell Shard Rocks | Upper Left | Shell Shard Cache #1 | Nothing. |  | Verified | ✓ |  |
| SSR | Shell Shard Rocks | Shell Shard Cache #1 | Upper Left | Nothing. |  | Verified | ✓ |  |
| LC | Left Crawl | Lower Left | Lower Left Wall | Cling Grip Either OR Easy Scuttlebrace OR Silk Soar |  | Verified | ✓ |  |
| LC | Left Crawl | Lower Left Wall | Lower Left | Nothing. (Falling) |  | Verified | ✓ |  |
| LC2 | Left Crawl 2 | Lower Left Wall | Lower Left Shelves | Cling Grip Right OR Easy Scuttlebrace OR (Faydown AND (Cling Grip Left OR (Medium Pogo Off Pharlid Diver AND Ledge Grab Right))) OR (Cling Grip Left AND Easy Pogo Off Pharlid Diver) |  | Verified | ✓ |  |
| LC2 | Left Crawl 2 | Lower Left Shelves | Lower Left Wall | Nothing. (Falling) |  | Verified | ✓ |  |
| LC3 | Left Crawl 3 | Lower Left Shelves | Pocket of Spikes | Nothing. (Falling) |  | Verified | ✓ |  |
| LC3 | Left Crawl 3 | Pocket of Spikes | Lower Left Shelves | Cling Grip Left OR (Faydown Cloak AND (Cling Grip Right OR Easy Pogo Off Pharlid)) OR Silk Soar OR Easy Scuttlebrace |  | Verified | ✓ |  |
| BS | Bellway Secret | Center | Spike Stairs | (Run AND (Cling Grip Left OR Medium Scuttlebrace) AND ((Dash Left AND Ledge Grab Left) OR Spike Pogo))  OR Faydown Cloak OR (Cling Grip Left AND Clawline Left x 2) |  | Verified | ✓ |  |
| BS | Bellway Secret | Spike Stairs | Center | Run  OR Clawline Right OR Sharpdart OR Spike Pogo |  | Verified | ✓ |  |
| STA | Staircase to Attic | Spike Pogos Will Work | Central Attic | Cling Grip Both OR Faydown Cloak OR (Cling Grip Right AND (Ledge Grab Left OR Flea Brew OR Run OR Dash Left OR Sharpdart OR Clawline Left OR Easy Beast Pogo OR Easy [Architect, Beast] Needle Strike)) OR (Ledge Grab Right AND (Clawline Left OR Sharpdart OR Cling Grip Left OR Dash Left OR Easy Beast Pogo OR Easy [Architect, Beast] Needle Strike OR Flea Brew)) |  | Verified | ✓ |  |
| STA | Staircase to Attic | Central Attic | Spike Pogos Will Work | Nothing. (Falling) |  | Verified | ✓ |  |
| SCL | Shard Cache Ledge | Shell Shard Cache #2 | Pocket of Spikes | Ledge Grab Right OR Cling Grip Right OR Easy Scuttlebrace OR Faydown Cloak OR Silk Soar |  | Verified | ✓ |  |
| SCL | Shard Cache Ledge | Pocket of Spikes | Shell Shard Cache #2 | Nothing. (Falling) |  | Verified | ✓ |  |
| SCG | Shard Cache Gap | Shell Shard Cache #2 | Lower Left Wall | (Faydown Cloak AND ((Run AND Ledge Grab Left) OR Cling Grip Left OR Easy Scuttlebrace)) OR ((Run OR Sharpdart OR Clawline Left) AND (Cling Grip Left OR Easy Scuttlebrace)) |  | Verified | ✓ |  |
| SCG | Shard Cache Gap | Lower Left Wall | Shell Shard Cache #2 | Spike Pogo OR Dash Right OR Clawline Right OR Sharpdart OR Faydown Cloak OR (Cling Grip Left AND Easy Naked Pogo) |  | Verified | ✓ |  |
| WIP | Wall in Pocket | Lower Left Wall | Pocket of Spikes | (Cling Grip Left AND (Easy Beast Pogo OR Drifter's Cloak OR (Dash Right AND (Easy Shaman Pogo)))) OR (Drifter's Cloak AND Dash Right) OR Sharpdart OR Clawline Right |  | Verified | ✓ |  |
| WIP | Wall in Pocket | Pocket of Spikes | Lower Left Wall | (Faydown Cloak AND ((Run AND Dash Left) OR  (Run AND Proficient Movement) OR Clawline Left OR Sharpdart)) |  | Verified | ✓ |  |
| TOP | Teeth of Pain | Center Spike Bend | Spike Pogos Will Work | (Spike Pogo AND (Cling Grip Right OR Faydown Cloak OR Medium Scuttlebrace OR Easy [Beast, Shaman] Pogo)) OR Medium Shaman Pogo |  | Verified | ✓ |  |
| TOP | Teeth of Pain | Spike Pogos Will Work | Center Spike Bend | Run  OR Spike Pogo  OR Drifter's Cloak OR Faydown Cloak |  | Verified | ✓ |  |
| UTB | Up the Bend | Center Spike Bend | Center | (Cling Grip Right AND (Proficient Movement AND Ledge Grab Right)) OR Faydown Cloak OR Silk Soar OR Cling Grip Both OR (Cling Grip Left AND Spike Pogo AND (Ledge Grab Left AND (Dash Left OR Drifter's Cloak OR Clawline Left OR Sharpdart))) OR (Cling Grip Left AND (Ledge Grab Right OR Easy Shaman Pogo)) |  | Verified | ✓ |  |
| UTB | Up the Bend | Center | Center Spike Bend | Nothing. (Falling) |  | Verified | ✓ |  |
| CTA | Center to Attic | Center | Central Attic | (Faydown Cloak AND (Cling Grip Either OR Easy Scuttlebrace)) OR Silk Soar |  | Verified | ✓ |  |
| CTA | Center to Attic | Central Attic | Center | Nothing. (Falling) |  | Verified | ✓ |  |
| OEA | Organ Exit Ascent | Far Right | Path to Organ Maze | Cling Grip Right OR Easy Scuttlebrace OR (Faydown Cloak AND (Cling Grip Left OR Silk Soar)) OR (Silk Soar AND Cling Grip Left) OR (Proficient Movement AND Silk Soar AND (Easy [Hunter, Architect, Beast] Pogo OR Medium Shaman Pogo OR Easy [Flea Brew, Plasmium, Voltvessels, Rune Rage, Thread Storm, Air Bind] Stall)) |  | Verified | ✓ |  |
| OEA | Organ Exit Ascent | Path to Organ Maze | Far Right | Nothing. (Falling) |  | Verified | ✓ |  |
| BTO | Below the Organ | Lower Organ Crawlspace | Upper Left | Activate Underworks Spool Room Upper Floor AND (Cling Grip Left OR Easy Scuttlebrace OR Silk Soar  OR (Faydown Cloak AND (Cling Grip Right OR Ledge Grab Either OR (Elite Ball Knowledge AND Dash Either AND ((Medium Beast Heal Stall AND Medium Beast Pogo) OR (Medium [Thread Storm, Rune Rage] Stall AND Medium Shaman Pogo)))))) |  | Verified | ✓ | EBK Dash marks usage of a stepjump in conjunction with paired reqs. |
| BTO | Below the Organ | Upper Left | Lower Organ Crawlspace | Activate Underworks Spool Room Upper Floor |  | Verified | ✓ |  |
| STC | Spikes to Crawlspace | Spike Stairs | Lower Organ Crawlspace | (Cling Grip Left AND (Run OR Spike Pogo OR Faydown Cloak OR Clawline Left OR Sharpdart)) |  | Verified | ✓ |  |
| STC | Spikes to Crawlspace | Lower Organ Crawlspace | Spike Stairs | Spike Pogo OR Dash Right  OR Easy Naked Pogo |  | Verified | ✓ |  |
| HCP | Hidden Crawlspace Gap | Lower Organ Crawlspace | Central Attic | Cling Grip Left OR Clawline Right  OR Dash Right OR Easy [Hunter, Architect, Beast] Pogo OR Easy Naked Pogo |  | Verified | ✓ |  |
| HCP | Hidden Crawlspace Gap | Central Attic | Lower Organ Crawlspace | Cling Grip Left  OR Easy Scuttlebrace OR Silk Soar OR (Faydown Cloak AND ((Flea Brew AND Medium Flea Brew Stall x 2) OR Ledge Grab Left OR (Proficient Movement AND Run AND Medium Beast Heal Stall AND Medium Beast Pogo) OR (Proficient Movement AND Run AND Medium Shaman Pogo AND Medium [Thread Storm, Rune Rage] Stall))) |  | Verified | ✓ |  |
| SPA | Spikes Point to Attic | Spike Stairs | Central Attic | Cling Grip Both OR (Cling Grip Right AND (Run  OR Clawline Right OR Sharpdart OR Dash Right OR Easy [Hunter, Beast, Architect, Shaman, Reaper] Pogo OR Medium Witch Pogo OR Easy Pogo Off Pharlid Diver)) OR Easy Scuttlebrace |  | Verified | ✓ |  |
| SPA | Spikes Point to Attic | Central Attic | Spike Stairs | (Run AND (Cling Grip Left OR Medium Scuttlebrace) AND ((Dash Left AND Ledge Grab Left) OR Spike Pogo))  OR Faydown Cloak |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Underworks: Break Wall #1 (Left OR Right) | Far Right | Nothing. |  | Verified | switch | ✓ |  |
| 2 | Underworks: Shell Shard Pillar #1 | Shell Shard Cache #2 | Nothing. |  | Verified | collectible | ✓ |  |
| 3 | Underworks: Shell Shard Pillar #2 | Shell Shard Cache #2 | Nothing. |  | Verified | collectible | ✓ |  |
| 4 | Underworks: Shell Shard Rock #2 | Shell Shard Cache #1 | Nothing. |  | Verified | collectible | ✓ |  |
| 5 | Underworks: Shard Bundle #1 | Shell Bundle Pickup | Nothing. |  | Verified | collectible | ✓ |  |
| 6 | Underworks: Shell Shard Rock #1 | Shell Shard Cache #1 | Nothing. |  | Verified | collectible | ✓ |  |
| 7 | Underworks Spool Room Upper Floor | Lower Organ Crawlspace | Break Wall Up |  | Verified | blockade | ✓ |  |
| 8 | Underworks Exhaust Organ Lever | Exhaust Organ Elevator | Flip Switch Left |  | Verified | switch | ✓ |  |
| 9 | Pharlid 1 | Spike Stairs | needle up OR needle down OR needle left |  | Verified | enemy | ✓ |  |
| 10 | Pharlid 2 | Central Attic | Needle Any |  | Verified | enemy | ✓ |  |
| 11 | Pharlid Diver 1 | Center Spike Bend | Needle Any |  | Verified | enemy | ✓ |  |
| 12 | Pharlid 3 | Lower Left Shelves | needle up OR needle down OR needle right |  | Verified | enemy | ✓ |  |
| 13 | Pharlid Diver 2 | Lower Left Wall | Needle Any |  | Verified | enemy | ✓ |  |
| 14 | Pharlid Diver 3 | Spike Pogos Will Work | Needle Any |  | Verified | enemy | ✓ |  |

## Notes

working on it - cry
added a little bit of logic - hutyrix

## Room Images

### Connections

[![Connections for Underworks Exhaust Organ Transit (Library_12)](../00-annotations/underworks/underworks-exhaust-organ-transit-connections.png)](../00-annotations/underworks/underworks-exhaust-organ-transit-connections.png)

### Checks

[![Checks for Underworks Exhaust Organ Transit (Library_12)](../00-annotations/underworks/underworks-exhaust-organ-transit-checks.png)](../00-annotations/underworks/underworks-exhaust-organ-transit-checks.png)

### Scene

[![Scene for Underworks Exhaust Organ Transit (Library_12)](../00-annotations/underworks/underworks-exhaust-organ-transit-scene.png)](../00-annotations/underworks/underworks-exhaust-organ-transit-scene.png)

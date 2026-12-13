# Underworks Twelfth Architect (Under_17)

**Game ID:** Under_17

**Contributors:** Rebel, Cry

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | One-way Entrance (Top) | ✓ |
| S2 | One-way Entrance (Bottom) | ✓ |
| S3 | Ground Floor West | ✓ |
| S4 | Shell Shard Cache | ✓ |
| S5 | Left Exit Bottom) | ✓ |
| S6 | First Floor | ✓ |
| S7 | Needolin Check Guy | ✓ |
| S8 | Second Floor | ✓ |
| S9 | Left Exit (Top) | ✓ |
| S10 | Ground Floor Corridor | ✓ |
| S11 | Ground Floor East | ✓ |
| S12 | Third Chorus | ✓ |

- **Ground Floor West:** Formerly Ground Floor

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FL | Far Left | Left Exit (Top) | [Underworks East Shaft (Under_13)](underworks-east-shaft.md) | TR | Nothing. |  | Verified | ✓ |  |
| FR | Far Right | Ground Floor West | [Underworks Silk Spool (Library_11b)](underworks-silk-spool.md) | L | Nothing. |  | Verified | ✓ |  |
| BL | Bottom Left | Left Exit Bottom) | [Underworks Clawline Room (Under_18)](underworks-clawline-room.md) | TL | Nothing. |  | Verified | ✓ |  |
| BR | Bottom Right | One-way Entrance (Bottom) | [Underworks Clawline Room (Under_18)](underworks-clawline-room.md) | TR | Nothing. |  | Verified | ✓ |  |
| UP | Upwards | One-way Entrance (Top) | [Whiteward Descent (Ward_06)](../whiteward/whiteward-descent.md) | B | Silk Soar  OR (Faydown AND Cling Grip Either AND Easy Damage Boost AND (Medium [Air Bind, Flea Brew] Stall x 2 OR (Elite Ball Knowledge AND Proficient Movement AND Dash Either AND (Medium Beast Heal Stall OR (Medium Thread Storm Stall AND Medium Shaman Pogo))))) |  | Verified | ✓ | Insanity that will likely only be useful in a future de-coupled ER rando maybe. Mandatory damage boost with vanilla connection, you are locked into standard bottom entrance jump-entry with no input control into spinning blades. - Cry 11/28 |
| AC | Architect Chapel | Second Floor | [Chapel of the Architect (Under_20)](chapel-of-the-architect.md) | L | have Architect's Key |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GTF | Ground to First | Ground Floor West | First Floor | Clawline Right OR  (Clawline Left AND (Sharpdart  OR Ledge Grab Right  OR Cling Grip Right  OR Dash Right  OR Drifter's Cloak  OR Faydown Cloak OR Flea Brew  OR Easy [Beast, Shaman] Pogo OR Easy [Plasmium, Voltvessels] Stall  OR Easy [Thread Storm, Rune Rage] Stall  OR Architect Slash Right)) OR (Faydown Cloak AND (Cling Grip Right  OR Ledge Grab Right  OR Easy Scuttlebrace  OR Medium [Flea Brew, Plasmium, Air Bind] Stall  OR Medium [Thread Storm, Rune Rage] Stall  OR Easy Shaman Pogo OR Easy Beast Needle Strike OR (Proficient Movement AND Elite Ball Knowledge AND Dash Left)))  OR silk soar |  | Verified | ✓ |  |
| GTF | Ground to First | First Floor | Ground Floor West | Nothing. (Fall) |  | Verified | ✓ |  |
| FTS | First to Second | First Floor | Second Floor | Silk Soar  OR (Faydown Cloak AND (Ledge Grab Either OR ((Medium Thread Storm Stall OR Hard Rune Rage Stall) AND Medium Shaman Pogo) OR (Elite Ball Knowledge AND Proficient Movement AND Dash Either AND Hard Beast Heal Stall)))  OR Cling Grip Either  OR Easy Scuttlebrace |  | Verified | ✓ |  |
| FTS | First to Second | Second Floor | First Floor | Nothing. (Fall) |  | Verified | ✓ |  |
| NC | Needolin Check | First Floor | Needolin Check Guy | Faydown Cloak OR Clawline Right OR Sharpdart OR Easy [Hunter, Architect, Beast, Shaman] Pogo OR Easy Naked Pogo |  | Verified | ✓ | same requirements lmao - Rebel Updated to account for ER and split the reqs in a more readable manner. - Cry 11/28 |
| NC | Needolin Check | Needolin Check Guy | First Floor | Nothing. (Fall) |  | Verified | ✓ |  |
| TE | Top Entrance | Ground Floor East | One-way Entrance (Top) | invalid |  | Verified | ✓ |  |
| TE | Top Entrance | One-way Entrance (Top) | Ground Floor East | Nothing. (Fall) |  | Verified | ✓ |  |
| BE | Bottom Entrance | One-way Entrance (Bottom) | Ground Floor East | Silk Soar OR (Faydown Cloak AND (Ledge Grab Either OR Medium [Flea Brew, Air Bind] Stall OR (Elite Ball Knowledge AND Proficient Movement AND Dash Either)))  OR Cling Grip Either  OR Easy Scuttlebrace |  | Verified | ✓ |  |
| BE | Bottom Entrance | Ground Floor East | One-way Entrance (Bottom) | invalid |  | Verified | ✓ |  |
| CS | Collect Shards | Ground Floor West | Shell Shard Cache | Nothing. (Fall) |  | Verified | ✓ |  |
| CS | Collect Shards | Shell Shard Cache | Ground Floor West | Silk Soar OR (Faydown Cloak AND (Ledge Grab Either OR Medium [Flea Brew, Air Bind] Stall OR (Elite Ball Knowledge AND Proficient Movement AND Dash Either))) OR Cling Grip Either OR Easy Scuttlebrace |  | Verified | ✓ | LOTTA this in this room. - Rebel EBK Dash implies the usage of a Stepjump to escape this subroom. - Cry 11/28 |
| ESL | Exit Stage Left | Ground Floor West | Left Exit Bottom) | Nothing. (Fall) |  | Verified | ✓ |  |
| ESL | Exit Stage Left | Left Exit Bottom) | Ground Floor West | Silk Soar  OR (Faydown Cloak AND (Ledge Grab Right OR (Easy Beast Pogo AND (Medium Flea Brew Stall x 2 OR (Medium Beast Heal Stall AND Medium Reserve Bind Stall) OR (Elite Ball Knowledge AND Dash Either AND Medium Beast Heal Stall))) OR ((Medium Thread Storm Stall OR Hard Rune Rage Stall) AND Easy Shaman Pogo)))  OR Cling Grip Either  OR Easy Scuttlebrace |  | Verified | ✓ | EBK Dash implies the usage of Stepjump with the other linked requirements to escape the subroom. - Cry 11/28 |
| OSL | ...Other Stage Left | Left Exit Bottom) | Left Exit (Top) | Silk Soar OR (Faydown Cloak AND (Cling Grip Either OR Easy Scuttlebrace)) OR (Drifter's Cloak AND Activate Underworks Architect Forge Fan Lever) |  | Verified | ✓ |  |
| OSL | ...Other Stage Left | Left Exit (Top) | Left Exit Bottom) | Nothing. (Fall) |  | Verified | ✓ |  |
| CW | Corridor West | Ground Floor Corridor | Ground Floor West | Nothing. |  | Verified | ✓ |  |
| CW | Corridor West | Ground Floor West | Ground Floor Corridor | Nothing. |  | Verified | ✓ |  |
| CE | Corridor East | Ground Floor Corridor | Ground Floor East | Nothing. |  | Verified | ✓ |  |
| CE | Corridor East | Ground Floor East | Ground Floor Corridor | Nothing. |  | Verified | ✓ |  |
| ETF | G. Floor East to First | Ground Floor East | First Floor | (Faydown Cloak  AND (Cling Grip Either OR Ledge Grab Either OR Easy Scuttlebrace OR Medium [Flea Brew, Plasmium, Air Bind] Stall OR Medium [Thread Storm, Rune Rage] Stall OR Easy Shaman Pogo  OR Easy Beast Needle Strike OR (Proficient Movement AND Elite Ball Knowledge AND Dash Either))) OR Silk Soar |  | Verified | ✓ |  |
| ETF | G. Floor East to First | First Floor | Ground Floor East | Nothing. |  | Verified | ✓ |  |
| RTC | Raise the Chorus | Needolin Check Guy | Third Chorus | Cling Grip Right OR Easy Scuttlebrace OR Silk Soar OR (Faydown Cloak AND (Cling Grip Left OR Ledge Grab Left OR (Medium Beast Heal Stall AND Medium Reserve Bind Stall AND Medium Beast Pogo) OR ((Medium Thread Storm Stall OR Hard Rune Rage Stall) AND Medium Shaman Pogo))) |  | Verified | ✓ |  |
| RTC | Raise the Chorus | Third Chorus | Needolin Check Guy | Nothing. (Fall) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Underworks: Shell Shard Cache #4 | Shell Shard Cache | Nothing. |  | Verified | collectible | ✓ |  |
| 2 | Underworks: Needolin Lore #2 | One-way Entrance (Top) | Needolin |  | Verified | lore | ✓ | futureproofing in case |
| 3 | Underworks: Needolin Lore #3 | Third Chorus | Needolin |  | Verified | lore | ✓ | futureproofing in case |
| 4 | Underworks Architect Forge Fan Lever | Left Exit Bottom) | Flip Switch Left OR Flip Switch Right |  | Verified | switch | ✓ |  |
| 5 | Twelfth Architect: Silkshot | First Floor | have Ruined Tool  AND (Spend 1 Craftmetals OR prereq silkshot forge daughter IN Deep Docks Forge OR prereq Silkshot Original IN Mount Fay Peak Bench) |  | Verified | collectible | ✓ | Hutyrix added some logic here, shouldn't change a thing, attempt to fix craftmetal softlocks |
| 6 | Twelfth Architect: Cogwork Wheel | First Floor | Spend 1 Craftmetals |  | Verified | collectible | ✓ |  |
| 7 | Twelfth Architect: Sawtooth Circlet | First Floor | Spend 1 Craftmetals |  | Verified | collectible | ✓ |  |
| 8 | Twelfth Architect: Scuttlebrace | First Floor | Spend 1 Craftmetals |  | Verified | collectible | ✓ |  |
| 9 | Twelfth Architect: Crafting Kit | First Floor | Nothing. |  | Verified | collectible | ✓ |  |
| 10 | Twelfth Architect: Architect's Key | First Floor | Get 25 Tools |  | Verified | collectible | ✓ |  |
| 11 | Twelfth Architect Pristine Core | First Floor | Have Architect's Melody AND Unlock Twelfth Architect: Cogwork Wheel  AND Unlock Twelfth Architect: Sawtooth Circlet  AND Unlock Twelfth Architect: Scuttlebrace  AND Unlock Twelfth Architect: Crafting Kit  AND Unlock Twelfth Architect: Architect's Key |  | Verified | collectible | ✓ | is this really nothing? - hero, 9/25 uhhhhh, no. i am have stupid and wrote that on autopilot - rebel, 10/2 |

## Room Images

### Connections

[![Connections for Underworks Twelfth Architect (Under_17)](../00-annotations/underworks/underworks-twelfth-architect-connections.png)](../00-annotations/underworks/underworks-twelfth-architect-connections.png)

### Checks

[![Checks for Underworks Twelfth Architect (Under_17)](../00-annotations/underworks/underworks-twelfth-architect-checks.png)](../00-annotations/underworks/underworks-twelfth-architect-checks.png)

### Scene

[![Scene for Underworks Twelfth Architect (Under_17)](../00-annotations/underworks/underworks-twelfth-architect-scene.png)](../00-annotations/underworks/underworks-twelfth-architect-scene.png)

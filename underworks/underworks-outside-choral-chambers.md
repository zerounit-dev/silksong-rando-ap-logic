# Underworks Outside Choral Chambers (Under_07c)

**Game ID:** Under_07c

**Contributors:** samupo, Rebel, hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Rosary | ✓ |
| S2 | Main | ✓ |
| S3 | Frayed String | ✓ |
| S4 | Floor | ✓ |
| S5 | Top Exit | ✓ |
| S6 | Lower Main | ✓ |
| S7 | Fan's Secr | ✓ |
| S8 | Main Second | ✓ |
| S9 | Top Floor | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left2 | Floor | [Underworks Shaft (Under_02)](underworks-shaft.md) | R4 | none |  | Verified | ✓ |  |
| T | top1 | Top Exit | [Choral Chambers Outisde Underworks (Under_07b)](../choral-chambers/choral-chambers-outisde-underworks.md) | B | activate Switch Outside Choral Chambers |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FM | Floor <> Main | Floor | Lower Main | Cling Grip Either  OR Easy Scuttlebrace  OR Silk Soar OR (Faydown Cloak AND Medium Pogo Off Drapefly AND Medium Shaman Pogo AND (Hard Shaman Pogo OR Ledge Grab Either)) |  | Verified | ✓ |  |
| FM | Floor <> Main | Lower Main | Floor | Nothing. (fall) |  | Verified | ✓ |  |
| MS | Main <> String | Lower Main | Frayed String | Activate Rosary Fan Vent Wall AND (Cling Grip Both OR Silk Soar OR (Easy Scuttlebrace AND Spike Pogo) OR (Cling Grip Either AND (Spike Pogo OR Faydown Cloak OR (Easy Naked Pogo AND Proficient Movement)))) |  | Verified | ✓ |  |
| MS | Main <> String | Frayed String | Lower Main | Activate Rosary Fan Vent Wall |  | Verified | ✓ |  |
| MR | Main <> Rosary | Lower Main | Rosary | Cling Grip Left OR Easy Scuttlebrace OR (Cling Grip Right AND Faydown Cloak) |  | Verified | ✓ |  |
| MR | Main <> Rosary | Rosary | Lower Main | Nothing. (Fall) |  | Verified | ✓ |  |
| MT | Main Second <> Top | Main Second | Top Floor | Silk Soar  OR Faydown Cloak  OR Cling Grip Left  OR Easy Scuttlebrace OR (Proficient Movement AND Medium Shaman Pogo AND Ledge Grab Right) OR (Proficient Movement AND Elite Ball Knowledge AND (Ledge Grab Right OR Cling Grip Right) AND Dash Either AND (Medium [Flea Brew, Air Bind] Stall OR Medium [Thread Storm, Rune Rage] Stall)) OR Medium Pogo Off Drapefly |  | Verified | ✓ |  |
| MT | Main Second <> Top | Top Floor | Main Second | Nothing. (Fall) |  | Verified | ✓ |  |
| FSC | Fan Shard Climb | Lower Main | Fan's Secr | Cling Grip Either  OR Easy Scuttlebrace OR Silk Soar |  | Verified | ✓ |  |
| FSC | Fan Shard Climb | Fan's Secr | Lower Main | Nothing. (Fall) |  | Verified | ✓ |  |
| LCM | Lower Climb to Main | Lower Main | Main | Cling Grip Left  OR (Cling Grip Right AND (Spike Pogo OR Faydown Cloak OR Easy Naked Pogo)) OR (Faydown Cloak AND Medium Shaman Pogo) |  | Verified | ✓ |  |
| LCM | Lower Climb to Main | Main | Lower Main | Nothing. (Fall) |  | Verified | ✓ |  |
| FSD | Fan Shard Drop | Main | Fan's Secr | Nothing. (Fall) |  | Verified | ✓ |  |
| FSD | Fan Shard Drop | Fan's Secr | Main | Cling Grip Either OR Easy Scuttlebrace OR Silk Soar OR Faydown Cloak OR (Elite Ball Knowledge AND Ledge Grab Either AND Dash Either AND (Medium [Flea Brew, Air Bind] Stall OR Medium [Thread Storm, Rune Rage] Stall)) |  | Verified | ✓ |  |
| M2L | Main Second Ledge | Main | Main Second | Faydown Cloak OR Silk Soar OR Cling Grip Right OR (Proficient Movement AND Elite Ball Knowledge AND (Ledge Grab Left OR Cling Grip Left) AND Dash Either AND (Medium [Flea Brew, Air Bind] Stall OR Medium [Thread Storm, Rune Rage] Stall)) OR (Proficient Movement AND (Spike Pogo OR Easy Shaman Pogo OR Medium Reaper Pogo) AND Ledge Grab Right AND ((Medium [Flea Brew, Air Bind] Stall OR Medium [Thread Storm, Rune Rage] Stall))) OR Medium Pogo Off Drapefly OR Easy Shaman Scuttle Slide OR (Proficient Movement AND Medium Shaman Pogo) |  | Verified | ✓ |  |
| M2L | Main Second Ledge | Main Second | Main | Nothing. (Fall) |  | Verified | ✓ |  |
| TR | Top Rise | Top Floor | Top Exit | Silk Soar  OR Faydown Cloak  OR Cling Grip Right  OR Easy Scuttlebrace  OR (Spike Pogo AND (Cling Grip Left  OR Ledge Grab Left  OR Easy Shaman Pogo)) OR Medium Pogo Off Drapefly |  | Verified | ✓ |  |
| TR | Top Rise | Top Exit | Top Floor | Nothing. (Fall) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Underworks The Other No-Fly-Zone Rosary String | Rosary | nothing |  | Verified | collectible | ✓ |  |
| 2 | Underworks No-Fly-Zone Rosary String | Rosary | nada |  | Verified | collectible | ✓ |  |
| 3 | Underworks Sawblade's Hard Earned Shell Shards | Fan's Secr | cling grip Either AND (dash Left OR clawline Left OR sharpdart) |  | Verified | collectible | ✓ |  |
| 4 | Underworks Fan Insured Rosary String | Frayed String | Free |  | Verified | collectible | ✓ |  |
| 5 | Rosary Fan Vent Wall | Lower Main | Break Wall Right |  | Verified | blockade | ✓ |  |
| 6 | Switch Outside Choral Chambers | Top Exit | flip switch either |  | Verified | switch | ✓ | old logic: flip switch up  possible with all pogos without falling off the platform |
| 7 | Drapefly 1 | Floor | free |  | Verified | enemy | ✓ |  |
| 8 | Drapefly 2 | Rosary | Nada |  | Verified | enemy | ✓ |  |
| 9 | Drapefly 3 | Top Exit | zilch |  | Verified | enemy | ✓ |  |
| 10 | Drapefly 4 | Main Second | nothing |  | Verified | enemy | ✓ |  |
| 11 | Drapemite 1 | Lower Main | nothing |  | Verified | enemy | ✓ |  |
| 12 | Underscrub 1 | Floor | free |  | Verified | enemy | ✓ |  |

## Notes

floor connection that is seemingly not in game

## Room Images

### Connections

[![Connections for Underworks Outside Choral Chambers (Under_07c)](../00-annotations/underworks/underworks-outside-choral-chambers-connections.png)](../00-annotations/underworks/underworks-outside-choral-chambers-connections.png)

### Checks

[![Checks for Underworks Outside Choral Chambers (Under_07c)](../00-annotations/underworks/underworks-outside-choral-chambers-checks.png)](../00-annotations/underworks/underworks-outside-choral-chambers-checks.png)

### Scene

[![Scene for Underworks Outside Choral Chambers (Under_07c)](../00-annotations/underworks/underworks-outside-choral-chambers-scene.png)](../00-annotations/underworks/underworks-outside-choral-chambers-scene.png)

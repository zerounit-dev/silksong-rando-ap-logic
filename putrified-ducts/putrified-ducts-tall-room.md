# Putrified Ducts Tall Room (Aqueduct_02)

**Game ID:** Aqueduct_02

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Top Left | ✓ |
| S2 | Bellway Door | ✓ |
| S3 | Middle Platform | ✓ |
| S4 | Lower Sewage Tunnel | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UL | left1 | Top Left | [Putrified Ducts Entrance (Aqueduct_01)](putrified-ducts-entrance.md) | R | None |  | Verified | ✓ |  |
| UR | right2 | Bellway Door | [Putrified Ducts Bellway (Bellway_Aqueduct)](putrified-ducts-bellway.md) | L | None |  | Verified | ✓ |  |
| ML | left3 | Middle Platform | [Putrified Ducts Map Room (Aqueduct_07)](putrified-ducts-map-room.md) | R | None |  | Verified | ✓ |  |
| MR | right3 | Middle Platform | [Putrified Ducts Rosary Room (Aqueduct_08)](putrified-ducts-rosary-room.md) | L | Prereq Breakable Sewer Grate 2 IN Putrified Ducts Rosary Room |  | Verified | ✓ |  |
| LL | left2 | Lower Sewage Tunnel | [Putrified Ducts Connection To Bilewater (Aqueduct_04)](putrified-ducts-connection-to-bilewater.md) | R | Prereq Breakable Sewer Grate |  | Verified | ✓ |  |
| LR | right1 | Lower Sewage Tunnel | [Putrified Ducts Lower Bridge Room (Aqueduct_03)](putrified-ducts-lower-bridge-room.md) | L | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UG | Upper Gap | Top Left | Bellway Door | Ledge grab Right OR Dash Right OR Sprint Right OR Drifters Cloak OR Faydown Cloak OR Cling Grip Right OR Cling Grip Left OR Silk Soar OR Clawline Right OR Sharpdart OR Scuttlebrace OR Easy Hunter Pogo OR Easy Reaper Pogo OR Easy Wanderer charge OR Easy Beast pogo OR Easy Witch Pogo OR Easy Architect pogo OR Architect attack right OR Easy Shaman Pogo OR Medium pogo off spit squit OR Easy thread storm stall OR Easy cross stitch stall OR Easy Rune Rage STall OR Easy Pale Nails stall OR flea brew jump OR Easy Flea Brew Stall OR Easy Flintslate stall OR Easy VoltVessels Stall OR Easy Plasmium stall OR Easy Air Bind Stall OR Easy Naked pogo |  | Verified | ✓ |  |
| UG | Upper Gap | Bellway Door | Top Left | Faydown Cloak OR Cling Grip left OR Silk Soar OR Scuttlebrace OR Medium Pogo off Spit Squit |  | Verified | ✓ |  |
| TS | The Shaft | Top Left | Middle Platform | None |  | Verified | ✓ |  |
| TS | The Shaft | Middle Platform | Top Left | Hard Pogo off Spit Squit OR Silk Soar OR Faydown Cloak OR ( Cling grip left AND ( Cling grip right OR ( Ledge Grab Left AND Easy Flea Brew stall ) ) ) |  | Verified | ✓ |  |
| TS2 | The Shaft 2 | Bellway Door | Middle Platform | None |  | Verified | ✓ |  |
| TS2 | The Shaft 2 | Middle Platform | Bellway Door | Hard Pogo off Spit Squit OR Silk Soar OR Faydown Cloak OR (Cling Grip Right AND ( Ledge Grab Left OR Cling Grip Left OR Dash left OR Clawline Left OR sharpdart OR Easy [Beast,Seafarer,Shaman] Pogo OR Easy Plasmium Stall OR Medium Delvers Drill Stall OR Medium Flea Brew Stall x 2 OR Hard Voltvessels stall  OR rosary cannon pogo)) OR (cling grip left AND medium scuttlebrace) OR ((ledge grab either OR cling grip left OR barnak elevator) AND medium shaman scuttle slide) |  | Verified | ✓ | Refined, Dec 19 2026. Probably overlooked sticking to the right wall a little bit more. |
| TT | The Tunnel | Middle Platform | Lower Sewage Tunnel | None |  | Verified | ✓ |  |
| TT | The Tunnel | Lower Sewage Tunnel | Middle Platform | Silk Soar OR ( faydown cloak AND ( cling grip either OR Scuttlebrace ) ) |  | Verified | ✓ | incorrectly thought this was possible without faydown/ silk soar |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Breakable Sewer Grate | Lower Sewage Tunnel | None |  | Verified | blockade | ✓ |  |
| 2 | Barnak 1 | Middle Platform | Hard Pogo off Spit Squit OR Silk Soar OR Faydown Cloak OR ( Cling Grip Right AND ( Ledge Grab Left OR Easy Beast Charge OR ( Easy Air Bind Stall AND Easy Beast Pogo ) OR Easy Shaman Pogo OR Cling Grip Left OR Easy Plasmium Stall OR Hard Voltvessels stall OR Medium Delvers Drill Stall ) ) |  | Verified | enemy | ✓ |  |
| 3 | Barnak 2 | Middle Platform | None |  | Verified | enemy | ✓ |  |
| 4 | Spit Squit 1 | Middle Platform | Hard Pogo off Spit Squit OR Silk Soar OR Faydown Cloak OR ( Cling Grip Right AND ( Ledge Grab Left OR Easy Beast Charge OR ( Easy Air Bind Stall AND Easy Beast Pogo ) OR Easy Shaman Pogo OR Cling Grip Left OR Easy Plasmium Stall OR Hard Voltvessels stall OR Medium Delvers Drill Stall ) ) |  | Verified | enemy | ✓ |  |
| 5 | Spit Squit 2 | Middle Platform | None |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Putrified Ducts Tall Room (Aqueduct_02)](../00-annotations/putrified-ducts/putrified-ducts-tall-room-connections.png)](../00-annotations/putrified-ducts/putrified-ducts-tall-room-connections.png)

### Checks

[![Checks for Putrified Ducts Tall Room (Aqueduct_02)](../00-annotations/putrified-ducts/putrified-ducts-tall-room-checks.png)](../00-annotations/putrified-ducts/putrified-ducts-tall-room-checks.png)

### Scene

[![Scene for Putrified Ducts Tall Room (Aqueduct_02)](../00-annotations/putrified-ducts/putrified-ducts-tall-room-scene.png)](../00-annotations/putrified-ducts/putrified-ducts-tall-room-scene.png)

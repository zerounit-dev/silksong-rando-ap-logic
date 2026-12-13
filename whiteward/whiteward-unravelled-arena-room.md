# Whiteward Unravelled Arena Room (Ward_02_boss)

**Game ID:** Ward_02_boss

**Contributors:** skai, Gallos

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Vertical Left | ✓ |
| S2 | Surgery Tables (Right) | ✓ |
| S3 | Surgery Tables (Left) | ✓ |
| S4 | Key Shaft | ✓ |
| S5 | Unravelled Arena | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T | Top | Vertical Left | [Whiteward Tunnel Room (Ward_02b)](whiteward-tunnel-room.md) | B | Silk Soar OR Faydown OR Cling Grip right OR easy Scuttlebrace OR ((easy shaman pogo OR easy [air heal,flea brew,rune rage] stall) AND cling grip left) |  | Verified | ✓ |  |
| R | Right | Surgery Tables (Right) | [Whiteward Entrance (Ward_01)](whiteward-entrance.md) | BL | Nothing |  | Verified | ✓ |  |
| B | Bottom | Unravelled Arena | [Confession Toll (Under_08)](../underworks/confession-toll.md) | T | Defeat The Unravelled Gauntlet |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SLV | Surgery Left to Vertical | Surgery Tables (Left) | Vertical Left | faydown cloak OR cling grip right OR silk soar x 2 OR  (Proficient Movement AND hard Scuttlebrace) OR (cling grip left AND easy shaman pogo) OR ((easy shaman pogo OR clawline right OR sharpdart) AND easy scuttlebrace) |  | Verified | ✓ |  |
| SLV | Surgery Left to Vertical | Vertical Left | Surgery Tables (Left) | Nothing (Falling) |  | Verified | ✓ |  |
| SRL | Surgery Right to Left | Surgery Tables (Right) | Surgery Tables (Left) | Nothing |  | Verified | ✓ |  |
| SRL | Surgery Right to Left | Surgery Tables (Left) | Surgery Tables (Right) | Nothing |  | Verified | ✓ |  |
| SKS | Surgery to Key Shaft | Surgery Tables (Left) | Key Shaft | Have Surgeon's Key |  | Verified | ✓ |  |
| SKS | Surgery to Key Shaft | Key Shaft | Surgery Tables (Left) | Have Surgeon's Key AND Silk Soar |  | Verified | ✓ | If boss soul missing |
| KSA | Key Shaft to Arena | Key Shaft | Unravelled Arena | Nothing (Falling) |  | Verified | ✓ |  |
| KSA | Key Shaft to Arena | Unravelled Arena | Key Shaft | Have Surgeon's Key AND Silk Soar |  | Verified | ✓ | If boss soul missing |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | The Unravelled - Silk Heart | Unravelled Arena | Defeat Boss: The Unravelled |  | Verified | collectible | ✓ |  |
| 2 | The Unravelled Gauntlet | Unravelled Arena | Combat Requirements |  | Verified | gauntlet | ✓ |  |
| 3 | Boss: The Unravelled | Unravelled Arena | Defeat The Unravelled Gauntlet AND Combat Requirements |  | Verified | boss | ✓ | Spawn conditions: wardBossDefeated=false FSM Boolean flags: wardBossEncountered |
| 4 | Dreg Husk 1 | Unravelled Arena | Defeat Boss: The Unravelled |  | Verified | enemy | ✓ | Spawn conditions: wardWoken=true |
| 5 | Dregwheel 1 | Unravelled Arena | Defeat Boss: The Unravelled |  | Verified | enemy | ✓ | Spawn conditions: wardWoken=true |
| 6 | Dreg Husk 2 | Unravelled Arena | Defeat Boss: The Unravelled |  | Verified | enemy | ✓ | Spawn conditions: wardWoken=true |
| 7 | Dregwheel 2 | Unravelled Arena | Defeat Boss: The Unravelled |  | Verified | enemy | ✓ | Spawn conditions: wardWoken=true |
| 8 | Dreg Husk 3 | Unravelled Arena | Invalid (Boss Summon) |  | Verified | enemy |  | Spawn conditions: wardBossDefeated=false FSM Boolean flags: wardBossEncountered |
| 9 | Dregwheel 3 | Unravelled Arena | Invalid (Boss Summon) |  | Verified | enemy |  | Spawn conditions: wardBossDefeated=false FSM Boolean flags: wardBossEncountered |
| 10 | Dreg Husk 4 | Unravelled Arena | Invalid (Boss Summon) |  | Verified | enemy |  | Spawn conditions: wardBossDefeated=false FSM Boolean flags: wardBossEncountered |
| 11 | Dregwheel 4 | Unravelled Arena | Invalid (Boss Summon) |  | Verified | enemy |  | Spawn conditions: wardBossDefeated=false FSM Boolean flags: wardBossEncountered |
| 12 | Dreg Husk 5 | Unravelled Arena | Invalid (Boss Summon) |  | Verified | enemy |  | Spawn conditions: wardBossDefeated=false FSM Boolean flags: wardBossEncountered |
| 13 | Dreg Husk 6 | Unravelled Arena | Invalid (Boss Summon) |  | Verified | enemy |  | Spawn conditions: wardBossDefeated=false FSM Boolean flags: wardBossEncountered |
| 14 | Dreg Husk 7 | Unravelled Arena | Invalid (Boss Summon) |  | Verified | enemy |  | Spawn conditions: wardBossDefeated=false FSM Boolean flags: wardBossEncountered |
| 15 | Dreg Husk 8 | Unravelled Arena | Invalid (Boss Summon) |  | Verified | enemy |  | Spawn conditions: wardBossDefeated=false FSM Boolean flags: wardBossEncountered |
| 16 | Dreg Husk 9 | Unravelled Arena | Invalid (Boss Summon) |  | Verified | enemy |  | Spawn conditions: wardBossDefeated=false FSM Boolean flags: wardBossEncountered |

## Room Images

### Connections

[![Connections for Whiteward Unravelled Arena Room (Ward_02_boss)](../00-annotations/whiteward/whiteward-unravelled-arena-room-connections.png)](../00-annotations/whiteward/whiteward-unravelled-arena-room-connections.png)

### Checks

[![Checks for Whiteward Unravelled Arena Room (Ward_02_boss)](../00-annotations/whiteward/whiteward-unravelled-arena-room-checks.png)](../00-annotations/whiteward/whiteward-unravelled-arena-room-checks.png)

### Scene

[![Scene for Whiteward Unravelled Arena Room (Ward_02_boss)](../00-annotations/whiteward/whiteward-unravelled-arena-room-scene.png)](../00-annotations/whiteward/whiteward-unravelled-arena-room-scene.png)

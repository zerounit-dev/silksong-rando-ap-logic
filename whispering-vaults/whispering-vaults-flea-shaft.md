# Whispering Vaults Flea Shaft (Library_01)

**Game ID:** Library_01

**Contributors:** Rebel, Gallos

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Top | ✓ |
| S2 | Bottom | ✓ |
| S3 | Flea Check | ✓ |
| S4 | Lower Platforms | ✓ |
| S5 | Upper Platforms | ✓ |
| S6 | CL platform | ✓ |

- **Top:** Self contained.

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BR | right2 | Bottom | [Whispering Vaults Hell (Library_04)](whispering-vaults-hell.md) | LL | Nothing. |  | Verified | ✓ |  |
| CL | left2 | Lower Platforms | [Grand Bellway Library (Library_03)](grand-bellway-library.md) | R | none |  | Verified | ✓ |  |
| TR | right1 | Top | [Whispering Vaults Hell (Library_04)](whispering-vaults-hell.md) | TL | Nothing. |  | Verified | ✓ |  |
| TL | left1 | Top | [Songclave Steam Tunnel (Library_02)](songclave-steam-tunnel.md) | BR | Nothing. |  | Verified | ✓ |  |
| BL | left3 | Bottom | [Whispering Vaults Vaultborn Lever (Library_15)](whispering-vaults-vaultborn-lever.md) | R | clear Whispering Vaults: Break Wall #4 |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GF | Ground to Floor 1 | Bottom | Lower Platforms | Silk Soar OR  (Faydown Cloak AND (Ledge grab either OR cling grip right OR easy scuttlebrace))  OR (easy pogo off Vaultborn AND (faydown OR ledge grab either)) OR cling grip left OR (easy scuttlebrace AND (ledge grab right OR easy shaman pogo)) |  | Verified | ✓ |  |
| GF | Ground to Floor 1 | Lower Platforms | Bottom | None (Falling) |  | Verified | ✓ |  |
| UT | Upwards Traversal | Lower Platforms | Upper Platforms | silk soar  OR (faydown AND (cling grip either OR easy scuttlebrace OR proficient movement (box pogo) OR easy pogo off vaultborn)) OR ((run OR clawline right OR easy beast pogo OR sharpdart OR easy architect charge OR drifters OR flea brew) AND cling grip right AND (proficient movement (box pogo) OR flea brew OR cling grip left OR clawline left OR sharpdart OR easy pogo off vaultborn OR dash left OR (ledge grab left AND easy [air heal, rune rage, parry, voltvessels, plasmium, thread storm] stall) OR drifters)) OR easy shaman scuttle slide |  | Verified | ✓ |  |
| UT | Upwards Traversal | Upper Platforms | Lower Platforms | None (Falling) |  | Verified | ✓ |  |
| FG | Flea Grab | Upper Platforms | Flea Check | Silk Soar  OR cling grip right OR (cling grip left AND (faydown OR ((run OR clawline right OR sharpdart OR drifters OR easy beast pogo OR easy architect charge OR (flea brew AND easy flea brew stall)) AND (proficient movement OR ledge grab right)))) OR easy scuttlebrace OR (faydown AND (ledge grab either OR easy pogo off lampbearer)) |  | Verified | ✓ |  |
| FG | Flea Grab | Flea Check | Upper Platforms | None (Falling) |  | Verified | ✓ |  |
| CLL | CL <> lower | Lower Platforms | CL platform | (easy pogo off [scrollreader,vaultborn] AND ledge grab right) OR medium pogo off vaultborn OR silk soar OR faydown |  | Verified | ✓ |  |
| CLL | CL <> lower | CL platform | Lower Platforms | none |  | Verified | ✓ |  |
| CCU | upper <> CL | Upper Platforms | CL platform | none |  | Verified | ✓ |  |
| CCU | upper <> CL | CL platform | Upper Platforms | silk soar OR (faydown AND cling grip left) OR (run AND (clawline right OR sharpdart) AND cling grip right) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Whispering Vaults: Flea #1 | Flea Check | Silk soar  OR (easy pogo off lampbearer AND faydown AND easy shaman pogo) OR (Activate Whispering Vaults - funny box AND ((cling grip left AND faydown AND ((cling grip right AND (dash right OR drifters OR easy architect charge)) OR (drifters AND ledge grab right) OR easy beast charge OR easy scuttlebrace OR clawline right x 2 OR sharpdart x 2))  OR (easy scuttlebrace AND faydown AND (clawline right x 2 OR sharpdart x 2 OR (easy [beast,reaper,shaman] pogo AND proficient movement AND (clawline right OR sharpdart))))  OR (faydown AND cling grip left AND proficient movement AND (easy [hunter,reaper,beast, architect,shaman] pogo OR (flea brew AND easy [wanderer,witch] pogo))))) |  | Verified | collectible | ✓ |  |
| 2 | Whispering Vaults: Break Wall #4 | Bottom | Break Wall Left |  | Verified | blockade | ✓ |  |
| 3 | Whispering Vaults - funny box | Upper Platforms | attack right AND attack up AND attack left |  | Verified | logic-point | ✓ |  |
| 4 | Vaultborn 1 | Lower Platforms | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 5 | Vaultborn 2 | Lower Platforms | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 6 | Vaultborn 3 | Upper Platforms | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 7 | Vaultborn 4 | Flea Check | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 8 | Vaultborn 5 | Bottom | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 9 | Vaultborn 6 | Lower Platforms | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 10 | Vaultborn 7 | Bottom | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 11 | Vaultborn 8 | Lower Platforms | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 12 | Vaultborn 9 | Upper Platforms | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 13 | Vaultborn 10 | Flea Check | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 14 | Vaultborn 11 | Upper Platforms | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 15 | Vaultborn 12 | Flea Check | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 16 | Vaultborn 13 | Lower Platforms | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 17 | Vaultborn 14 | Top | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 18 | Vaultborn 15 | Top | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased, seenScholarAcolytes |
| 19 | Scrollreader 1 | Lower Platforms | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 20 | Scrollreader 2 | Upper Platforms | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 21 | Drapemite 1 | Upper Platforms | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 22 | Drapemite 2 | Upper Platforms | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 23 | Drapefly 1 | Flea Check | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 24 | Lampbearer 1 | Upper Platforms | Normal World Spawn |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Whispering Vaults Flea Shaft (Library_01)](../00-annotations/whispering-vaults/whispering-vaults-flea-shaft-connections.png)](../00-annotations/whispering-vaults/whispering-vaults-flea-shaft-connections.png)

### Checks

[![Checks for Whispering Vaults Flea Shaft (Library_01)](../00-annotations/whispering-vaults/whispering-vaults-flea-shaft-checks.png)](../00-annotations/whispering-vaults/whispering-vaults-flea-shaft-checks.png)

### Scene

[![Scene for Whispering Vaults Flea Shaft (Library_01)](../00-annotations/whispering-vaults/whispering-vaults-flea-shaft-scene.png)](../00-annotations/whispering-vaults/whispering-vaults-flea-shaft-scene.png)

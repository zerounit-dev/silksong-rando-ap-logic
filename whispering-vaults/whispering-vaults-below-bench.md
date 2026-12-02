# Whispering Vaults Below Bench (Library_06)

**Game ID:** Library_06

**Contributors:** Rebel, Gallos

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Bottom | ✓ |
| S2 | Middle | ✓ |
| S3 | Rosary | ✓ |
| S4 | Right Exit | ✓ |
| S5 | Top | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BL | left2 | Bottom | [Whispering Vaults East To West (Library_05)](whispering-vaults-east-to-west.md) | BR | Nothing. |  | Verified | ✓ |  |
| R | right1 | Right Exit | [Whispering Vaults Totally Not White Palace (Library_07)](whispering-vaults-totally-not-white-palace.md) | BL | Nothing. |  | Verified | ✓ |  |
| TL | left1 | Middle | [Whispering Vaults East To West (Library_05)](whispering-vaults-east-to-west.md) | TR | Nothing. |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LA | Lower Ascent | Bottom | Middle | Silk soar OR (cling grip left AND (clawline right OR sharpdart OR faydown OR drifters OR dash right OR easy beast pogo OR easy [wanderer, architect] charge OR flea brew OR easy [plasmium,voltvessels] stall x 2)) OR easy shaman scuttle slide OR (faydown AND (ledge grab either OR cling grip right OR easy scuttlebrace)) OR (easy shaman pogo AND proficient movement AND cling grip right) |  | Verified | ✓ |  |
| LA | Lower Ascent | Middle | Bottom | none |  | Verified | ✓ |  |
| MT | middle <> top | Middle | Top | (faydown AND (cling grip left OR easy scuttlebrace)) OR silk soar OR cling grip right OR (scuttlebrace AND easy shaman pogo) |  | Verified | ✓ |  |
| MT | middle <> top | Top | Middle | none |  | Verified | ✓ |  |
| TR | top to right | Top | Right Exit | Activate Library Sliding Plat AND (cling grip right OR (faydown AND ledge grab right)  OR easy scuttlebrace  OR (cling grip left AND ((clawline right x 2 OR sharpdart x 2 OR faydown OR (ledge grab right AND (clawline right OR sharpdart)))))) |  | Verified | ✓ |  |
| MR | middle to right | Middle | Right Exit | silk soar |  | Verified | ✓ |  |
| MR | middle to right | Right Exit | Middle | none |  | Verified | ✓ |  |
| HA | Higher Ascent | Top | Rosary | silk soar  OR (Activate Library Sliding Plat rosaries AND ((cling grip right AND (faydown OR run OR dash right))  OR (Proficient movement AND (easy [reaper,beast,architect,shaman] pogo (box pogo) OR ((faydown OR run)  AND (easy naked pogo (box pogo) OR easy [hunter,wanderer,witch] pogo (box pogo))))) OR (faydown AND easy scuttlebrace))) |  | Verified | ✓ |  |
| HA | Higher Ascent | Rosary | Top | Nothing (Fall) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | AP Minor Cache - Whispering Vaults - Rosary Cache #4 | Rosary | Nothing. |  | Verified | resource | ✓ |  |
| 2 | Whispering Vaults: Rosary Cache #3 | Rosary | Nothing. |  | Verified | resource | ✓ |  |
| 3 | Whispering Vaults: Rosary Dish #2 | Rosary | Nothing. |  | Verified | resource | ✓ |  |
| 4 | Library Sliding Plat | Bottom | attack right AND attack up |  | Verified | logic-point | ✓ |  |
| 5 | Library Sliding Plat rosaries | Middle | attack up |  | Verified | logic-point | ✓ |  |
| 6 | Vaultborn 1 | Middle | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased |
| 7 | Vaultborn 2 | Middle | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased |
| 8 | Vaultborn 3 | Bottom | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased |
| 9 | Vaultborn 4 | Bottom | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased |
| 10 | Vaultborn 5 | Middle | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | FSM Boolean flags: scholarAcolytesReleased |
| 11 | Vaultkeeper 1 | Bottom | none |  | Verified | enemy | ✓ | FSM Boolean flags: encounteredLibraryEntryBattle |
| 12 | Scrollreader 1 | Middle | none |  | Verified | enemy | ✓ |  |
| 13 | Giant Drapemite 1 | Rosary | none |  | Verified | enemy | ✓ |  |
| 14 | Drapemite 1 | Middle | none |  | Verified | enemy | ✓ | Spawn conditions: scholarAcolytesReleased=false |
| 15 | Void Mass 1 | Middle | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 16 | Lampbearer 1 | Middle | none |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Whispering Vaults Below Bench (Library_06)](../00-annotations/whispering-vaults/whispering-vaults-below-bench-connections.png)](../00-annotations/whispering-vaults/whispering-vaults-below-bench-connections.png)

### Checks

[![Checks for Whispering Vaults Below Bench (Library_06)](../00-annotations/whispering-vaults/whispering-vaults-below-bench-checks.png)](../00-annotations/whispering-vaults/whispering-vaults-below-bench-checks.png)

### Scene

[![Scene for Whispering Vaults Below Bench (Library_06)](../00-annotations/whispering-vaults/whispering-vaults-below-bench-scene.png)](../00-annotations/whispering-vaults/whispering-vaults-below-bench-scene.png)

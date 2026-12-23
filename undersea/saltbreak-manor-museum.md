# Saltbreak Manor Museum (Bay_Mansion_Interior)

**Game ID:** Bay_Mansion_Interior

**Contributors:** Pilky

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | bottom | ✓ |
| S2 | hidden passage | ✓ |
| S3 | museum | ✓ |
| S4 | middle | ✓ |
| S5 | top | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B | bot1 | hidden passage | [Saltbreak Manor Basement (Bay_Mansion_Basement)](saltbreak-manor-basement.md) | T | none |  | Verified | ✓ |  |
| L1 | left1 | museum | [Saltbreak Manor Island (Bay_Mansion)](saltbreak-manor-island.md) | R3 | clear museum exit plank |  | Verified | ✓ |  |
| L2 | left2 | bottom | [Saltbreak Manor Island (Bay_Mansion)](saltbreak-manor-island.md) | R4 | activate lower door button |  | Verified | ✓ |  |
| R | right1 | middle | [Saltbreak Manor Island (Bay_Mansion)](saltbreak-manor-island.md) | L2 | clear L2 plank IN saltbreak manor island |  | Verified | ✓ |  |
| T | top1 | top | [Saltbreak Manor Main Floor (Bay_Mansion_Interior_top)](saltbreak-manor-main-floor.md) | B | activate bench shortcut AND (cling grip either OR faydown OR silk soar OR easy scuttlebrace OR easy shaman pogo OR easy beast charge OR ((easy bind stall OR medium [flea brew,thread storm,rune rage,parry,pale nails] stall) AND easy [beast,seafarer,architect] pogo) OR easy plasmium stall) |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HW | hidden wall | bottom | hidden passage | break wall right |  |  | ✓ |  |
| HW | hidden wall | hidden passage | bottom | break wall left  AND (faydown OR silk soar OR cling grip right OR easy scuttlebrace OR easy shaman pogo OR ((cling grip left OR ledge grab left) AND (easy [hunter,reaper,beast,architect,seafarer] pogo OR medium [wanderer,witch] pogo))) |  | Verified | ✓ |  |
| BS | bottom shaft | middle | bottom | none |  | Verified | ✓ |  |
| BS | bottom shaft | bottom | middle | silk soar OR cling grip either OR easy scuttlebrace |  | Verified | ✓ |  |
| MM | middle to museum | middle | museum | cling grip either OR ledge grab left OR faydown OR silk soar OR easy scuttlebrace OR (ledge grab right AND (easy shaman pogo OR easy plasmium stall OR easy beast charge OR medium beast bind stall OR (medium bind stall AND medium voltvessels stall) OR cbt seafarer pogo)) |  | Verified | ✓ |  |
| MM | middle to museum | museum | middle | none |  | Verified | ✓ |  |
| TM | top to museum | top | museum | cling grip either OR ledge grab left OR faydown OR silk soar OR easy scuttlebrace  OR dash left OR sprint left OR drifters OR clawline left OR sharpdart OR easy [shaman,beast] pogo OR easy [beast,architect] charge OR easy [plasmium,voltvessels] stall OR medium beast bind stall OR (medium hunter pogo AND medium silkshot original stall) OR (hard architect pogo AND hard silkshot original stall) OR cbt seafarer pogo |  | Verified | ✓ |  |
| TM | top to museum | museum | top | cling grip either OR ledge grab both OR faydown OR silk soar OR easy scuttlebrace OR easy shaman pogo OR medium plasmium stall x 3  OR (ledge grab left AND ((sprint right AND (dash left OR clawline left OR sharpdart)) OR (easy beast charge OR easy plasmium stall x 2))) |  | Verified | ✓ |  |
| MT | middle to top | top | middle | none |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Breakable Wall |  |  |  |  | blockade | ✓ |  |
| 2 | manor commandment | bottom | cling grip left OR silk soar  OR (faydown AND (cling grip right OR ledge grab right OR clawline left OR sharpdart OR easy scuttlebrace))  OR (medium scuttlebrace AND (easy scuttleglide OR clawline left OR sharpdart OR drifters)) |  |  | lore | ✓ |  |
| 3 | lower door button | bottom | none |  |  | switch | ✓ |  |
| 4 | bench shortcut | top | none |  |  | switch | ✓ |  |
| 5 | museum exit plank | museum | break wall left |  |  | blockade | ✓ |  |
| 6 | reelers rite wish promised | museum |  |  |  | event | ✓ |  |
| 7 | reelers rite wish granted | museum | after reelers rite wish promised AND get 12 unique fish |  |  | event | ✓ |  |
| 8 | linecaster | museum | after reelers rite wish promised |  |  | collectible | ✓ |  |
| 9 | linecaster lure | museum | after reelers rite wish promised |  |  | collectible | ✓ |  |
| 10 | Reeler's Rite - Memory Locket | museum | after reelers rite wish granted |  |  | collectible | ✓ |  |
| 11 | lava lure | museum | after reelers rite wish granted AND get 22 unique fish |  |  | collectible | ✓ |  |
| 12 | bedchamber key | museum | after reelers rite wish granted AND get 36 unique fish |  |  | collectible | ✓ |  |
| 13 | reelers memento | museum | after reelers rite wish granted AND get 60 unique fish |  |  | collectible | ✓ |  |
| 14 | Squib 1 | bottom | none |  |  | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Saltbreak Manor Museum (Bay_Mansion_Interior)](../00-annotations/undersea/saltbreak-manor-museum-connections.png)](../00-annotations/undersea/saltbreak-manor-museum-connections.png)

### Checks

[![Checks for Saltbreak Manor Museum (Bay_Mansion_Interior)](../00-annotations/undersea/saltbreak-manor-museum-checks.png)](../00-annotations/undersea/saltbreak-manor-museum-checks.png)

### Scene

[![Scene for Saltbreak Manor Museum (Bay_Mansion_Interior)](../00-annotations/undersea/saltbreak-manor-museum-scene.png)](../00-annotations/undersea/saltbreak-manor-museum-scene.png)

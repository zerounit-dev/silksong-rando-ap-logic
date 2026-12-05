# Underworks Below Vaultkeeper (Library_12b)

**Game ID:** Library_12b

**Contributors:** Rebel, herounit

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | left exit area | ✓ |
| S2 | column a | ✓ |
| S3 | column b upper | ✓ |
| S4 | column b lower | ✓ |
| S5 | rest area | ✓ |
| S6 | column c upper | ✓ |
| S7 | column d lower | ✓ |
| S8 | column d upper | ✓ |
| S9 | top exit platform | ✓ |
| S10 | dead end | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | Left | left exit area | [Underworks Exhaust Organ Transit (Library_12)](underworks-exhaust-organ-transit.md) | R | none |  | Verified | ✓ |  |
| T | Top | top exit platform | [Vaultkeeper Cauldron Entrance (Library_10)](../whispering-vaults/vaultkeeper-cauldron-entrance.md) | B | silk soar OR faydown OR cling grip either OR easy scuttlebrace |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S1 | shaft 1 | left exit area | column a | cling grip either OR easy scuttlebrace |  | Verified | ✓ |  |
| S1 | shaft 1 | column a | left exit area | none (falling) |  | Verified | ✓ |  |
| S2U | shaft 2 upper | column a | column b upper | cling grip either OR easy shaman pogo OR ( spike pogo AND ledge grab right) OR faydown OR easy scuttlebrace |  | Verified | ✓ |  |
| S2U | shaft 2 upper | column b upper | column a | none (falling) |  | Verified | ✓ |  |
| S2L | shaft 2 lower | column b lower | column a | cling grip either OR faydown OR easy scuttlebrace |  | Verified | ✓ |  |
| S2L | shaft 2 lower | column a | column b lower | none (falling) |  | Verified | ✓ |  |
| S3U | shaft 3 upper | column c upper | column b upper | cling grip right OR easy shaman pogo OR ( spike pogo AND ( ledge grab left OR cling grip left ) ) OR easy scuttlebrace |  | Verified | ✓ |  |
| S3U | shaft 3 upper | column b upper | column c upper | none (falling) |  | Verified | ✓ |  |
| S3M | shaft 3 middle | column b lower | column c upper | cling grip either OR ledge grab right OR faydown OR easy shaman pogo OR easy scuttlebrace |  | Verified | ✓ |  |
| S3M | shaft 3 middle | column c upper | column b lower | none (falling) |  | Verified | ✓ |  |
| S3L | shaft 3 lower | rest area | column b lower | cling grip either OR easy scuttlebrace |  | Verified | ✓ |  |
| S3L | shaft 3 lower | column b lower | rest area | none (falling) |  | Verified | ✓ |  |
| S4L | shaft 4 lower | column c upper | column d lower | cling grip either OR faydown OR ( spike pogo AND ledge grab right ) OR easy shaman pogo OR easy scuttlebrace |  | Verified | ✓ |  |
| S4L | shaft 4 lower | column d lower | column c upper | none (falling) |  | Verified | ✓ |  |
| S4U | shaft 4 upper | column d lower | column d upper | cling grip either OR easy scuttlebrace |  | Verified | ✓ |  |
| S4U | shaft 4 upper | column d upper | column d lower | none (falling) |  | Verified | ✓ |  |
| UE | upper escape | column d upper | top exit platform | cling grip right OR easy scuttlebrace OR ( faydown AND ( ledge grab left OR cling grip left ) ) |  | Verified | ✓ |  |
| UE | upper escape | top exit platform | column d upper | none (falling) |  | Verified | ✓ |  |
| S5 | shaft 5 | dead end | column d lower | cling grip left |  | Verified | ✓ | spikes on both walls prevent scuttlebrace and cling grip left is just barely enough to get back out of here with well placed jumps |
| S5 | shaft 5 | column d lower | dead end | none (falling) |  | Verified | ✓ | fall is a tiny bit tight but not too bad - hero, 12/3 |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Underworks: Needolin Lore #1 | dead end | needolin |  | Verified | lore | ✓ |  |
| 2 | Underworks: Shell Shard Cache #1 | rest area | none |  | Verified | collectible | ✓ |  |

## Room Images

### Connections

[![Connections for Underworks Below Vaultkeeper (Library_12b)](../00-annotations/underworks/underworks-below-vaultkeeper-connections.png)](../00-annotations/underworks/underworks-below-vaultkeeper-connections.png)

### Checks

[![Checks for Underworks Below Vaultkeeper (Library_12b)](../00-annotations/underworks/underworks-below-vaultkeeper-checks.png)](../00-annotations/underworks/underworks-below-vaultkeeper-checks.png)

### Scene

[![Scene for Underworks Below Vaultkeeper (Library_12b)](../00-annotations/underworks/underworks-below-vaultkeeper-scene.png)](../00-annotations/underworks/underworks-below-vaultkeeper-scene.png)

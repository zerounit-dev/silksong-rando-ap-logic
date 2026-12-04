# Whispering Vaults East To West (Library_05)

**Game ID:** Library_05

**Contributors:** Rebel, Gallos

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Top | ✓ |
| S2 | Center | ✓ |
| S3 | Bottom | ✓ |
| S4 | Shard | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BL | Bottom Left | Bottom | [Whispering Vaults Hell (Library_04)](whispering-vaults-hell.md) | LR | Nothing. |  | Verified | ✓ |  |
| BR | Bottom Right | Bottom | [Whispering Vaults Below Bench (Library_06)](whispering-vaults-below-bench.md) | BL | Nothing. |  | Verified | ✓ |  |
| TR | Top Right | Top | [Whispering Vaults Below Bench (Library_06)](whispering-vaults-below-bench.md) | TL | Nothing. |  | Verified | ✓ |  |
| TL | Top Left | Top | [Whispering Vaults Hell (Library_04)](whispering-vaults-hell.md) | CR | Nothing. |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| VL | Vertical Low | Bottom | Center | Activate Whispering Vaults Shard Ladder AND (Silk Soar OR Cling Grip right OR (Faydown Cloak AND (easy shaman pogo OR Ledge Grab right)) OR (easy scuttlebrace AND (easy shaman pogo OR faydown))) |  | Verified | ✓ |  |
| VH | Vertical High | Center | Top | easy scuttlebrace OR silk soar OR cling grip right OR (faydown AND cling grip left) |  | Verified | ✓ |  |
| MS | Mask Shard | Top | Shard | Silk Soar OR (Activate Whispering Vaults Shard Box AND (Proficient movement OR Cling Grip left OR (Easy Scuttlebrace AND (faydown OR easy shaman pogo))))  OR (elite ball knowledge AND faydown AND (cling grip right OR (cling grip left AND hard shaman pogo AND dash left))) |  | Verified | ✓ |  |
| MS | Mask Shard | Shard | Top | Nothing. (Fall) |  | Verified | ✓ |  |
| VH | Vertical High | Top | Center | activate Whispering Vaults Shard Box |  | Verified | ✓ |  |
| VL | Vertical Low | Center | Bottom | Activate Whispering Vaults Shard Ladder |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Whispering Vaults: Mask Shard #1 | Shard | Nothing. |  | Verified | collectible | ✓ |  |
| 2 | Whispering Vaults Shard Ladder | Bottom | attack up |  | Verified | switch | ✓ |  |
| 3 | Whispering Vaults Shard Box | Center | Activate Whispering Vaults Shard Ladder AND Attack Up |  | Verified | logic-point | ✓ | default state is down, activated state is up. |
| 4 | Drapemite 1 | Center | Invalid |  | Verified | enemy | ✓ | Disabled; no activation found. |
| 5 | Drapemite 2 | Center | Invalid |  | Verified | enemy | ✓ | Disabled; no activation found. |

## Room Images

### Connections

[![Connections for Whispering Vaults East To West (Library_05)](../00-annotations/whispering-vaults/whispering-vaults-east-to-west-connections.png)](../00-annotations/whispering-vaults/whispering-vaults-east-to-west-connections.png)

### Checks

[![Checks for Whispering Vaults East To West (Library_05)](../00-annotations/whispering-vaults/whispering-vaults-east-to-west-checks.png)](../00-annotations/whispering-vaults/whispering-vaults-east-to-west-checks.png)

### Scene

[![Scene for Whispering Vaults East To West (Library_05)](../00-annotations/whispering-vaults/whispering-vaults-east-to-west-scene.png)](../00-annotations/whispering-vaults/whispering-vaults-east-to-west-scene.png)

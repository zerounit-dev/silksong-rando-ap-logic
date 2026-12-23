# BEEG flea (Arborium_08)

**Game ID:** Arborium_08

**Contributors:** heric

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | volt | ✓ |
| S2 | left | ✓ |
| S3 | middle | ✓ |
| S4 | upper | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B | bot1 | volt | [Memorium Voltnest (Arborium_07)](memorium-voltnest.md) | T | nada |  | Verified | ✓ |  |
| L | left1 | left | [Memorium Start Shaft (Arborium_01)](memorium-start-shaft.md) | T | nada |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ML | middle to left | middle | left | none (fall) |  | Verified | ✓ |  |
| ML | middle to left | left | middle | cling grip either  OR (faydown cloak AND easy scuttlebrace AND (ledge grab right OR (clawline right x 1 AND proficient movement)))  OR (faydown cloak AND medium scuttlebrace AND (drifters cloak OR clawline left x 1) AND (ledge grab right OR (clawline right x 1 AND proficient movement)))  OR hard scuttlebrace |  | Verified | ✓ |  |
| MR | middle to right | middle | volt | none (fall) |  | Verified | ✓ |  |
| MR | middle to right | volt | middle | cling grip either OR easy silk soar cancel OR (easy scuttlebrace AND (drifters cloak OR clawline right x 1 OR sharpdart) AND (ledge grab left OR faydown cloak))  OR medium scuttlebrace  OR (silksoar AND (clawline left x 1 OR faydown OR sharpdart OR (dash left AND ledge grab left)))  OR (faydown AND ledge grab left AND medium beast reserve bind stall) |  | Verified | ✓ |  |
| HF | huge flea | upper | middle | none (fall) |  | Verified | ✓ |  |
| HF | huge flea | middle | upper | cling grip either OR ledge grab either OR faydown OR silk soar OR easy scuttlebrace OR easy [beast,shaman] pogo  OR easy [plasmium,flea brew,voltvessels] stall OR medium beast bind stall OR easy beast needle strike |  | Verified | ✓ | heric: someone listed a hard bind stall and im prob just bad but couldnt recreate  Pilky: hmm i'm sure I did that but now I can't recreate it either, removing it for now ig |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Big flea wall | left | nada |  | Verified | blockade | ✓ | custom name |
| 2 | Flea: Memorium - Huge Flea | upper | cling grip either OR ledge grab either OR faydown OR silk soar OR easy shaman pogo OR easy beast charge OR medium beast bind stall OR easy plasmium stall OR easy scuttlebrace  OR easy [pimpillo,thread storm] use OR easy curveclaw use x 2 OR medium voltvessels use x 2 OR medium [throwing ring,threefold pin,pale nails] use x 4 OR hard [silkshot twelfth architect] use x 4 |  | Verified | collectible | ✓ | either reach the actual flea platform      or break the cage from below |
| 3 | Huge Flea 1 | upper | none |  | Verified | enemy | ✓ | Put his reqs as none because he doesn't have any particular combat reqs   - Moriko |

## Room Images

### Connections

[![Connections for BEEG flea (Arborium_08)](../00-annotations/memorium/beeg-flea-connections.png)](../00-annotations/memorium/beeg-flea-connections.png)

### Checks

[![Checks for BEEG flea (Arborium_08)](../00-annotations/memorium/beeg-flea-checks.png)](../00-annotations/memorium/beeg-flea-checks.png)

### Scene

[![Scene for BEEG flea (Arborium_08)](../00-annotations/memorium/beeg-flea-scene.png)](../00-annotations/memorium/beeg-flea-scene.png)

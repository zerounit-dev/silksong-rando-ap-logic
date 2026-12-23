# Slab Infleatween Top (Slab_04)

**Game ID:** Slab_04

**Contributors:** MayaXTG

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Left | ✓ |
| S2 | Bottom | ✓ |
| S3 | Platforms | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | Bottom | [Slab Cell (Slab_03)](slab-cell.md) | F2T | none |  | Verified | ✓ |  |
| T | top1 | Platforms | [Slab Flea Prison (Slab_13)](slab-flea-prison.md) | B | silk soar OR cling grip right OR scuttlebrace OR ( faydown AND ( medium enemy pogo off [guardfly,drapefly] OR ( cling grip left AND easy enemy pogo off [guardfly,drapefly] ))) |  | Verified | ✓ | logic from rightmost platform |
| B | bot1 | Bottom | [Slab Infleatween Bottom (Slab_05)](slab-infleatween-bottom.md) | U | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PB | Platforms Bottom | Platforms | Bottom | none (falling) |  | Verified | ✓ |  |
| PB | Platforms Bottom | Bottom | Platforms | ((faydown cloak OR cling grip any OR ledge grab any) AND medium pogo off guardfly ) OR silk soar |  | Verified | ✓ |  |
| BL | Bottom Left | Left | Bottom | none (falling) |  | Verified | ✓ |  |
| BL | Bottom Left | Bottom | Left | ledge grab left OR easy pogo off guardfly OR cling grip left OR faydown cloak OR silk soar OR scuttlebrace OR (medium stepjump AND hard delvers drill stall) |  | Verified | ✓ |  |
| PL | Platforms Left | Platforms | Left | none (falling) |  | Verified | ✓ |  |
| PL | Platforms Left | Left | Platforms | hard pogo off guardfly OR faydown cloak OR silk soar  OR (cling grip right AND ( dash right OR clawline right 2 OR sharpdart 2 OR easy beast pogo))  OR (cling grip left AND (dash right OR clawline right 3 OR sharpdart 3 OR easy beast pogo))  OR (easy scuttlebrace AND (clawline right OR sharpdart OR hard [flea brew,flintslate,plasmium] stall 3))   OR medium shaman scuttle slide OR (medium stepjump right AND hard scuttlebrace (dash right is kinda required afterwards, but you use scuttlebrace regardless so it shouldn't make a diffrence)) |  | Verified | ✓ | logic to rightmost platform |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | The Slab - Shard Bundle | Left | none |  | Verified | collectible | ✓ |  |
| 2 | Drapefly 1 | Platforms | none |  | Verified | enemy | ✓ |  |
| 3 | Drapefly 2 | Platforms | none |  | Verified | enemy | ✓ |  |
| 4 | Guardfly 1 | Left | none |  | Verified | enemy | ✓ |  |
| 5 | Guardfly 2 | Bottom | none |  | Verified | enemy | ✓ |  |

## Notes

this room sucks

## Room Images

### Connections

[![Connections for Slab Infleatween Top (Slab_04)](../00-annotations/the-slab/slab-infleatween-top-connections.png)](../00-annotations/the-slab/slab-infleatween-top-connections.png)

### Checks

[![Checks for Slab Infleatween Top (Slab_04)](../00-annotations/the-slab/slab-infleatween-top-checks.png)](../00-annotations/the-slab/slab-infleatween-top-checks.png)

### Scene

[![Scene for Slab Infleatween Top (Slab_04)](../00-annotations/the-slab/slab-infleatween-top-scene.png)](../00-annotations/the-slab/slab-infleatween-top-scene.png)

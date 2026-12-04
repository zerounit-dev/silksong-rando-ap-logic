# Memorium Bench (Arborium_04)

**Game ID:** Arborium_04

**Contributors:** heric, Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Bench | ✓ |
| S2 | Mossmir enclosure left | ✓ |
| S3 | Mossmir enclosure centre | ✓ |
| S4 | Mossmir enclosure Right | ✓ |
| S5 | Egg room | ✓ |
| S6 | Vine wall left | ✓ |
| S7 | Vine wall right | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | Bench | [Memorium Start Shaft (Arborium_01)](memorium-start-shaft.md) | LLR | nada |  | Verified | ✓ |  |
| R | right1 | Mossmir enclosure Right | [Memorium Seed Shooty (Arborium_03)](memorium-seed-shooty.md) | BL | nada |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | wall | Bench | Mossmir enclosure left | prereq glass wall |  | Verified | ✓ |  |
| 1 | wall | Mossmir enclosure left | Bench | prereq glass wall |  | Verified | ✓ |  |
| VW1 | Vine wall 1 | Mossmir enclosure left | Mossmir enclosure centre | prereq vinewall 1 |  | Verified | ✓ |  |
| VW1 | Vine wall 1 | Mossmir enclosure centre | Mossmir enclosure left | prereq vinewall 1 |  | Verified | ✓ |  |
| VW2 | Vine wall 2 | Mossmir enclosure centre | Mossmir enclosure Right | prereq vinewall 2 |  | Verified | ✓ |  |
| VW2 | Vine wall 2 | Mossmir enclosure Right | Mossmir enclosure centre | prereq vinewall 2 |  | Verified | ✓ |  |
| LLW | Left to left wall | Mossmir enclosure left | Vine wall left | None |  | Verified | ✓ |  |
| CLW | Centre to left wall | Mossmir enclosure centre | Vine wall left | none |  | Verified | ✓ |  |
| RRW | Right to Right Wall | Mossmir enclosure Right | Vine wall right | None |  | Verified | ✓ |  |
| CRW | Centre to Right wall | Mossmir enclosure centre | Vine wall right | None |  | Verified | ✓ |  |
| EGG | Egg | Mossmir enclosure Right | Egg room | Cling grip either OR scuttlebrace OR silk soar |  | Verified | ✓ |  |
| EGG | Egg | Egg room | Mossmir enclosure Right | None |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Memorium - Mossbery | Mossmir enclosure Right | none |  | Verified | collectible | ✓ |  |
| 2 | Glass wall | Mossmir enclosure left | None |  | Verified | blockade | ✓ |  |
| 3 | Vinewall 1 | Vine wall left | None |  | Verified | blockade | ✓ |  |
| 4 | Vinewall 2 | Vine wall right | None |  | Verified | blockade | ✓ |  |
| 5 | Mossgrub 1 | Egg room | None |  | Verified | enemy | ✓ |  |
| 6 | MossBone Cocoon (2) 1 | Egg room | None |  | Verified | enemy | ✓ |  |
| 7 | Mossgrub 2 | Mossmir enclosure Right | None |  | Verified | enemy | ✓ |  |
| 8 | MossBone Cocoon (3) 1 | Egg room | None |  | Verified | enemy | ✓ |  |
| 9 | MossBone Cocoon (1) 1 | Egg room | None |  | Verified | enemy | ✓ |  |
| 10 | Marrowmaw 1 | Mossmir enclosure Right | None |  | Verified | enemy | ✓ |  |
| 11 | MossBone Cocoon 1 | Egg room | None |  | Verified | enemy | ✓ |  |
| 12 | Mossmir 1 | Egg room | None |  | Verified | enemy | ✓ |  |
| 13 | Mossgrub 3 | Mossmir enclosure Right | None |  | Verified | enemy | ✓ |  |
| 14 | Mossgrub 4 | Egg room | None |  | Verified | enemy | ✓ |  |
| 15 | Mossgrub 5 | Egg room | None |  | Verified | enemy | ✓ |  |
| 16 | MossBone Cocoon (2)(Clone) 1 | Egg room | None |  | Verified | enemy | ✓ |  |
| 17 | MossBone Cocoon (3)(Clone) 1 | Egg room | None |  | Verified | enemy | ✓ |  |
| 18 | MossBone Cocoon (1)(Clone) 1 | Egg room | None |  | Verified | enemy | ✓ |  |
| 19 | Marrowmaw 2 | Mossmir enclosure Right | None |  | Verified | enemy | ✓ |  |
| 20 | MossBone Cocoon(Clone) 1 | Egg room | None |  | Verified | enemy | ✓ |  |
| 21 | Mossgrub 6 | Mossmir enclosure Right | None |  | Verified | enemy | ✓ |  |
| 22 | Mossgrub 7 | Egg room | None |  | Verified | enemy | ✓ |  |
| 23 | Mossmir 2 | Mossmir enclosure left | None |  | Verified | enemy | ✓ |  |
| 24 | Mossmir 3 | Mossmir enclosure left | None |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Memorium Bench (Arborium_04)](../00-annotations/memorium/memorium-bench-connections.png)](../00-annotations/memorium/memorium-bench-connections.png)

### Checks

[![Checks for Memorium Bench (Arborium_04)](../00-annotations/memorium/memorium-bench-checks.png)](../00-annotations/memorium/memorium-bench-checks.png)

### Scene

[![Scene for Memorium Bench (Arborium_04)](../00-annotations/memorium/memorium-bench-scene.png)](../00-annotations/memorium/memorium-bench-scene.png)

# Bilewater Flea Rescue (Shadow_28)

**Game ID:** Shadow_28

**Contributors:** Herchey, Hutyrix and NOT 8bitdo (awful ass controller firmware) and NOT pico8 (quite good video game console, check this: https://www.lexaloffle.com/bbs/?pid=73854) 

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | upper | ✓ |
| S2 | lower | ✓ |
| S3 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right | lower | [Bilewater East Column (Shadow_09)](bilewater-east-column.md) | ML | none |  | Verified | ✓ | blockade on other side of this door has no impact on this direction |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UL | lower to upper | lower | upper | Scuttlebrace OR  cling grip left OR  (faydown AND cling grip right)  OR (cling grip right AND ((ledge grab right AND proficient movement) OR easy [hunter,wanderer] voltwater pogo OR medium shaman pogo OR hard [air bind,thread storm,parry,rune rage,pale nails,flea brew,plasmium,flintslate] stall)) OR  (faydown AND hard [hunter,wanderer] voltwater pogo AND (CBT wanderer voltwater pogo OR ledge grab left)) |  | Verified | ✓ | Hutyrix found some skips |
| UL | lower to upper | upper | lower | none |  | Verified | ✓ |  |
| GF | go fish | lower | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Bilewater - The Flea That Bilewater Thieves Stole | upper | none |  | Verified | collectible | ✓ | Formerly: Flea: Bilewater - Thieves |
| 2 | Snitchfly 1 | upper | none |  | Verified | enemy | ✓ | Not going to mark this as anything special special given that the thieves return - hero, 12/6  Spawn conditions: SavedFlea_Shadow_28=false |
| 3 | Snitchfly 2 | upper | none |  | Verified | enemy | ✓ | Spawn conditions: SavedFlea_Shadow_28=false |
| 4 | Snitchfly 3 | upper | none |  | Verified | enemy | ✓ | Spawn conditions: thievesReturnedToShadow28=true |
| 5 | Fishing Spot 1 — Swamp Bilewater Low | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Bilewater Flea Rescue (Shadow_28)](../00-annotations/bilewater/bilewater-flea-rescue-connections.png)](../00-annotations/bilewater/bilewater-flea-rescue-connections.png)

### Checks

[![Checks for Bilewater Flea Rescue (Shadow_28)](../00-annotations/bilewater/bilewater-flea-rescue-checks.png)](../00-annotations/bilewater/bilewater-flea-rescue-checks.png)

### Scene

[![Scene for Bilewater Flea Rescue (Shadow_28)](../00-annotations/bilewater/bilewater-flea-rescue-scene.png)](../00-annotations/bilewater/bilewater-flea-rescue-scene.png)

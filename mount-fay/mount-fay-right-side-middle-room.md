# Mount Fay Right Side Middle Room (Peak_07)

**Game ID:** Peak_07

**Contributors:** Pyxl, hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Bottom | ✓ |
| S2 | Pinstress Arena | ✓ |
| S3 | Shell Shard Slope | ✓ |
| S4 | Top | ✓ |

## Explanations

| Name | Reference | Notes |
| --- | --- | --- |
| [Mount Fay &#45; Silk Soar to Top](https://youtu.be/WZreNF402bI) | Mount Fay &#45; Silk Soar to Top | Second segment of the video&#46; |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C1 | top1 | Top | [FayForn (Peak_08b)](fayforn.md) | F1 | None |  | Verified | ✓ |  |
| C2 | top2 | Top | [FayForn (Peak_08b)](fayforn.md) | F2 | Silk Soar |  | Verified | ✓ |  |
| C3 | top3 | Top | [FayForn (Peak_08b)](fayforn.md) | F3 | Silk Soar |  | Verified | ✓ |  |
| F1 | bot1 | Bottom | [Mount Fay Entrance (Peak_01)](mount-fay-entrance.md) | C1 | None |  | Verified | ✓ |  |
| F2 | bot2 | Bottom | [Mount Fay Entrance (Peak_01)](mount-fay-entrance.md) | C2 | None |  | Verified | ✓ |  |
| F3 | bot3 | Bottom | [Mount Fay Entrance (Peak_01)](mount-fay-entrance.md) | C3 | None |  | Verified | ✓ |  |
| F4 | bot4 | Bottom | [Mount Fay Entrance (Peak_01)](mount-fay-entrance.md) | C4 | None |  | Verified | ✓ |  |
| F5 | bot5 | Bottom | [Mount Fay Entrance (Peak_01)](mount-fay-entrance.md) | DU | INVALID |  | Verified | ✓ | Doesnt Have an inverse |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WA | Wall | Bottom | Pinstress Arena | &#40; &#40; Cling Grip Both OR &#40; Cling Grip Left AND Spike Pogo &#41; &#41; AND &#40; &#40; Faydown Cloak AND intended pogo off driftlin AND Spike Pogo &#41; OR &#40; Clawline Both AND intended pogo off driftlin &#41; OR &#40; Hard Reaper crest Pogo AND Dash Both AND Sprint Both AND Drifters Cloak AND Hard Flea Brew Stall AND Hard Air Bind Stall &#41; &#41; &#41;   OR &#40;elite ball knowledge AND easy silk soar cancel AND easy damage boost 3 (see [Mount Fay &#45; Silk Soar to Top](https://youtu.be/WZreNF402bI))&#41; |  | Verified | ✓ |  |
| WA | Wall | Pinstress Arena | Bottom | None |  | Verified | ✓ |  |
| LS | Lower Slope | Bottom | Shell Shard Slope | Silk SOar OR ( cling Grip Left AND ( Faydown Cloak OR Clawline Left OR ( Dash Both AND Drifters Cloak AND Easy Reaper Crest Pogo ) ) ) |  | Verified | ✓ |  |
| LS | Lower Slope | Shell Shard Slope | Bottom | None |  | Verified | ✓ |  |
| US | Upper Slope | Pinstress Arena | Shell Shard Slope | None |  | Verified | ✓ |  |
| US | Upper Slope | Shell Shard Slope | Pinstress Arena | Faydown Cloak AND Cling Grip Left AND  Proficient Movement  AND Spike Pogo |  | Verified | ✓ |  |
| UW | Upper Wall | Pinstress Arena | Top | &#40; Cling Grip Both AND &#40; &#40; Clawline Both OR Faydown Cloak &#41; OR &#40; Dash Both AND Drifters Cloak AND Sharpdart AND Proficient movement &#41; &#41; &#41;  OR &#40;elite ball knowledge AND silk soar (see [Mount Fay &#45; Silk Soar to Top](https://youtu.be/WZreNF402bI))&#41; |  | Verified | ✓ |  |
| UW | Upper Wall | Top | Pinstress Arena | None |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Mount Fay Warm Bench | Bottom | None |  | Verified | bench | ✓ |  |
| 2 | Mount Fay - Shell Shard Cache #5 | Shell Shard Slope | None |  | Verified | resource | ✓ |  |
| 3 | Mount Fay - Shell Shard Cache #6 | Shell Shard Slope | None |  | Verified | resource | ✓ |  |
| 4 | Mount Fay - Shell Shard Cache #7 | Shell Shard Slope | None |  | Verified | resource | ✓ |  |
| 5 | Pinstress Boss Fight | Pinstress Arena | ( complete Fatal Resolve Wish Promised IN Windy Pinstress Room OR (  complete Fatal Resolve Wish Promised IN Bellhart Wish Wall AND complete Read Pinstress Note IN Windy Pinstress Room ) ) AND Combat Requirements |  | Verified | boss | ✓ | confirmed that you need to read the note if you start from the wish wall  Spawn conditions: Pinstress Battle accepted=true, Pinstress Battle completed=false FSM Boolean flags: visitedIceCore |
| 6 | Fatal Resolve Wish Granted | Pinstress Arena | defeat Pinstress Boss Fight |  | Verified | event | ✓ |  |
| 7 | Pin Badge | Pinstress Arena | complete Pinstress Boss Fight |  | Verified | collectible | ✓ |  |
| 8 | Driftlin 1 | Pinstress Arena | None |  | Verified | enemy | ✓ | FSM Boolean flags: visitedIceCore  doesn't seem to affect logic - hero, 12/19 |
| 9 | Driftlin 2 | Pinstress Arena | None |  | Verified | enemy | ✓ | FSM Boolean flags: visitedIceCore  doesn't seem to affect logic - hero, 12/19 |
| 10 | Driftlin 3 | Top | None |  | Verified | enemy | ✓ |  |
| 11 | Driftlin 4 | Top | None |  | Verified | enemy | ✓ |  |
| 12 | Driftlin 5 | Pinstress Arena | None |  | Verified | enemy | ✓ |  |
| 13 | Driftlin 6 | Bottom | None |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Mount Fay Right Side Middle Room (Peak_07)](../00-annotations/mount-fay/mount-fay-right-side-middle-room-connections.png)](../00-annotations/mount-fay/mount-fay-right-side-middle-room-connections.png)

### Checks

[![Checks for Mount Fay Right Side Middle Room (Peak_07)](../00-annotations/mount-fay/mount-fay-right-side-middle-room-checks.png)](../00-annotations/mount-fay/mount-fay-right-side-middle-room-checks.png)

### Scene

[![Scene for Mount Fay Right Side Middle Room (Peak_07)](../00-annotations/mount-fay/mount-fay-right-side-middle-room-scene.png)](../00-annotations/mount-fay/mount-fay-right-side-middle-room-scene.png)

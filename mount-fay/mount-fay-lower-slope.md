# Mount Fay Lower Slope (Peak_05)

**Game ID:** Peak_05

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Bottom | ✓ |
| S2 | Ceiling Area | ✓ |
| S3 | Right Exit | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C | top2 | Ceiling Area | [Mount Fay Upper Slope (Peak_08)](mount-fay-upper-slope.md) | F | None |  | Verified | ✓ |  |
| F | bot1 | Bottom | [Mount Fay Bench Toll (Bellway_Peak)](mount-fay-bench-toll.md) | C | None |  | Verified | ✓ |  |
| R | right3 | Right Exit | [Mount Fay Frozen Flea (Peak_05c)](mount-fay-frozen-flea.md) | L | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SH | Shaft | Ceiling Area | Right Exit | Complete Mount Fay Slope Lever |  | Verified | ✓ |  |
| SH | Shaft | Right Exit | Ceiling Area | Complete Mount Fay Slope Lever AND ( ( Faydown Cloak AND Drifters Cloak AND Cling Grip Either AND Sharpdart ) OR Silk Soar OR ( Clawline Both AND Faydown Cloak AND Cling Grip Either ) ) |  | Verified | ✓ |  |
| BS | Big Slope | Right Exit | Bottom | cloaked OR (medium naked pogo AND medium damage boost x 1) |  | Verified | ✓ | old logic: none |
| BS | Big Slope | Bottom | Right Exit | Faydown Cloak OR ( Cling Grip Both AND Clawline Right )   OR (CBT shaman scuttle slide AND intended pogo off driftlin AND silk soar) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Mount Fay Slope Lever | Ceiling Area | None |  | Verified | switch | ✓ |  |
| 2 | Driftlin 1 | Right Exit | None |  | Verified | enemy | ✓ |  |
| 3 | Driftlin 2 | Right Exit | Faydown Cloak |  | Verified | enemy | ✓ |  |
| 4 | Driftlin 3 | Bottom | Silk soar x 1 |  | Verified | enemy | ✓ | easiest from bottom with soar |
| 5 | Driftlin 4 | Right Exit | attack up (non-crest-dependent) |  | Verified | enemy | ✓ |  |
| 6 | Driftlin 5 | Right Exit | None |  | Verified | enemy | ✓ |  |
| 7 | Driftlin 6 | Right Exit | None |  | Verified | enemy | ✓ |  |
| 8 | Driftlin 7 | Bottom | faydown OR  ((cling grip either OR easy scuttlebrace) AND (clawline right x 1 OR sharpdart OR (dash right AND proficient movement (slope climbing)))) |  | Verified | enemy | ✓ | the easiest driftlin to kill, from both sides (if you do not have attack up) |
| 9 | Driftlin 8 | Right Exit | None |  | Verified | enemy | ✓ |  |
| 10 | Driftlin 9 | Bottom | Faydown Cloak OR ( Cling Grip Both AND Clawline Right ) |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Mount Fay Lower Slope (Peak_05)](../00-annotations/mount-fay/mount-fay-lower-slope-connections.png)](../00-annotations/mount-fay/mount-fay-lower-slope-connections.png)

### Checks

[![Checks for Mount Fay Lower Slope (Peak_05)](../00-annotations/mount-fay/mount-fay-lower-slope-checks.png)](../00-annotations/mount-fay/mount-fay-lower-slope-checks.png)

### Scene

[![Scene for Mount Fay Lower Slope (Peak_05)](../00-annotations/mount-fay/mount-fay-lower-slope-scene.png)](../00-annotations/mount-fay/mount-fay-lower-slope-scene.png)

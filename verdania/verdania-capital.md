# Verdania Capital (Clover_04b)

**Game ID:** Clover_04b

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Right Transition | ✓ |
| S2 | Left Arena | ✓ |
| S3 | The door | ✓ |
| S4 | Lilypads | ✓ |
| S5 | Ledge Transition | ✓ |
| S6 | Centre Bulb | ✓ |
| S7 | Fishing Spot 1 | ✓ |
| S8 | Fishing Spot 2 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | Right Transition | [Verdania Right Side Tall Room (Clover_03)](verdania-right-side-tall-room.md) | UL | None |  | Verified | ✓ |  |
| D | door1 | The door | [Clover Dancers (Clover_10)](clover-dancers.md) | L | ( get 5 Verdania Shards AND Prereq Palestag IN Palestag ) OR ( Get 12 verdania shards ) |  | Verified | ✓ |  |
| UL | left1 | Ledge Transition | [Verdania Kindanir Egg Room (Clover_11)](verdania-kindanir-egg-room.md) | R | None |  | Verified | ✓ |  |
| LL | left2 | Left Arena | [Verdania Left Side Tall Room (Clover_05c)](verdania-left-side-tall-room.md) | MR | None | TODO | Verified | ✓ | does this exit force you to complete the gauntlet? matters for ER/soul rando - hero, 12/25 |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NP | Nuphar Gap | Right Transition | Lilypads | Swim OR ( easy pogo off nuphar AND ( Sprint left OR Clawline Left OR Sharpdart OR Faydown Cloak OR Drifters Cloak ) ) |  | Verified | ✓ |  |
| NP | Nuphar Gap | Lilypads | Right Transition | Swim OR ( easy pogo off nuphar AND ( Sprint right OR Clawline right OR Sharpdart OR Faydown Cloak OR Drifters Cloak ) ) |  | Verified | ✓ |  |
| RL | Right Lake | Lilypads | Centre Bulb | Swim OR clawline left OR Sharpdart OR Drifters Cloak OR ( ( Sprint Left OR Dash Left OR Faydown Cloak ) AND ( Sprint Left OR Dash Left OR Faydown Cloak ) ) |  | Verified | ✓ |  |
| RL | Right Lake | Centre Bulb | Lilypads | Swim OR clawline Right OR Sharpdart OR Drifters Cloak OR ( ( Sprint Right OR Dash RIght OR Faydown Cloak ) AND ( Sprint RIght OR Dash Right OR Faydown Cloak ) ) |  | Verified | ✓ |  |
| LL | Left Lake | Centre Bulb | Left Arena | Swim OR ( Easy pogo off Nuphar AND ( ( Easy Beast Crest Pogo AND Easy pogo off Nuphar AND Easy Pogo off Pendra ) OR Clawline Left OR ( Sharpdart AND ( Dash left OR Drifters Cloak OR Faydown Cloak OR Sprint left OR Easy Beast Crest Pogo OR Easy Reaper Pogo OR  Easy Shaman Pogo ) ) OR ( Sprint Left AND ( Faydown Cloak OR Drifters Cloak ) ) ) ) |  | Verified | ✓ |  |
| LL | Left Lake | Left Arena | Centre Bulb | Swim OR ( Easy pogo off Nuphar AND ( ( Easy Beast Crest Pogo AND Easy pogo off Nuphar AND Easy Pogo off Pendra ) OR Clawline Right OR ( Sharpdart AND ( Dash Right OR Drifters Cloak OR Faydown Cloak OR Sprint Right OR Easy Beast Crest Pogo OR Easy Reaper Pogo OR  Easy Shaman Pogo ) ) OR ( Sprint Right AND ( Faydown Cloak OR Drifters Cloak ) ) ) ) |  | Verified | ✓ |  |
| LB | Lower BUlbing | Centre Bulb | Ledge Transition | Easy Shaman Pogo OR Easy Reaper Pogo OR ( ( Ledge Grab Left OR Cling Grip Left ) AND ( Easy Witch Pogo OR Medium Beast Crest Pogo OR Easy Wanderer Pogo OR Easy Hunter Pogo OR Clawline Left ) ) OR Faydown Cloak OR Silk Soar |  | Verified | ✓ |  |
| LB | Lower BUlbing | Ledge Transition | Centre Bulb | None |  | Verified | ✓ |  |
| UB | Upper Bulbing | Centre Bulb | The door | Silk Soar OR ( Faydown Cloak AND Cling Grip both ) |  | Verified | ✓ |  |
| UB | Upper Bulbing | The door | Centre Bulb | None |  | Verified | ✓ |  |
| GF1 | go fish 1 | Left Arena | Fishing Spot 2 | defeat Verdanir Arena |  | Verified | ✓ |  |
| GF2 | go fish 2 | Right Transition | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |
| GF3 | go fish 3 | Centre Bulb | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Verdanir Arena | Left Arena | Combat Requirements |  | Verified | gauntlet | ✓ |  |
| 2 | Verdanir 1 | The door | ( get 5 Verdania Shards AND Prereq Palestag IN Palestag ) OR ( Get 12 verdania shards ) |  | Verified | enemy | ✓ |  |
| 3 | Verdanir 2 | Left Arena | None |  | Verified | enemy | ✓ | Doesnt Respawn |
| 4 | Verdanir 3 | Left Arena | None |  | Verified | enemy | ✓ | Doesnt Respawn |
| 5 | Kindanir 1 | Left Arena | None |  | Verified | enemy | ✓ | Doesnt Respawn |
| 6 | Kindanir 2 | Left Arena | None |  | Verified | enemy | ✓ | Doesnt Respawn |
| 7 | Escalion 1 | Left Arena | None |  | Verified | enemy | ✓ | Doesnt Respawn |
| 8 | Escalion 2 | Left Arena | None |  | Verified | enemy | ✓ | Doesnt Respawn |
| 9 | Verdanir 4 | Left Arena | None |  | Verified | enemy | ✓ | Doesnt Respawn |
| 10 | Verdanir 5 | Left Arena | None |  | Verified | enemy | ✓ | Doesnt Respawn |
| 11 | Nuphar 1 | Lilypads | None |  | Verified | enemy | ✓ | Nuphar jank included |
| 12 | Nuphar 2 | Lilypads | None |  | Verified | enemy | ✓ |  |
| 13 | Nuphar 3 | Lilypads | None |  | Verified | enemy | ✓ |  |
| 14 | Nuphar 4 | Centre Bulb | None |  | Verified | enemy | ✓ |  |
| 15 | Nuphar 5 | Centre Bulb | None |  | Verified | enemy | ✓ |  |
| 16 | Nuphar 6 | Left Arena | None |  | Verified | enemy | ✓ |  |
| 17 | Pendra 1 | Left Arena | None |  | Verified | enemy | ✓ |  |
| 18 | Pendra 2 | Centre Bulb | None |  | Verified | enemy | ✓ |  |
| 19 | Escalion 3 | Lilypads | None |  | Verified | enemy | ✓ |  |
| 20 | Fishing Spot 1 — Verdania | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 21 | Fishing Spot 2 — Verdania | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Verdania Capital (Clover_04b)](../00-annotations/verdania/verdania-capital-connections.png)](../00-annotations/verdania/verdania-capital-connections.png)

### Checks

[![Checks for Verdania Capital (Clover_04b)](../00-annotations/verdania/verdania-capital-checks.png)](../00-annotations/verdania/verdania-capital-checks.png)

### Scene

[![Scene for Verdania Capital (Clover_04b)](../00-annotations/verdania/verdania-capital-scene.png)](../00-annotations/verdania/verdania-capital-scene.png)

# Sister Splinter (Shellwood_18)

**Game ID:** Shellwood_18

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Left side | ✓ |
| S2 | Right Side | ✓ |
| S3 | Top SIde | ✓ |
| S4 | Arena | ✓ |
| S5 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | Left side | [Cling Grip Room (Shellwood_10)](cling-grip-room.md) | MR | None |  | Verified | ✓ |  |
| R | right1 | Right Side | [Shellwood Upper Bellhart Entrance (Shellwood_13)](shellwood-upper-bellhart-entrance.md) | UL | None |  | Verified | ✓ |  |
| C | top1 | Top SIde | [Shellwood Top Room (Shellwood_26)](shellwood-top-room.md) | F | Cling Grip Left OR Scuttlebrace OR Cling Grip Right OR Silk Soar OR Faydown Cloak |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RW | Rightwall but acutally still left | Right Side | Top SIde | ( ( Cling Grip Left OR Medium Scuttlebrace ) AND (  Sprint left OR Faydown Cloak OR Drifters Cloak OR Clawline Left ) ) OR ( Cling Grip Left AND Dash Left ) OR ( Medium Scuttlebrace AND Medium Shaman Pogo ) OR ( faydown cloak AND cling grip right ) |  | Verified | ✓ |  |
| RW | Rightwall but acutally still left | Top SIde | Right Side | Easy Hunter Pogo OR Easy Beast Pogo OR Easy Architect Pogo OR ( Ledge Grab Right AND ( Medium Reaper Pogo OR Medium Shaman Pogo ) ) OR Dash Right OR Drifters Cloak OR Faydown Cloak OR Clawline Right OR Scuttlebrace OR Swim OR Sharpdart |  | Verified | ✓ |  |
| A1 | Arena 1 | Left side | Arena | None |  | Verified | ✓ |  |
| A1 | Arena 1 | Arena | Left side | prereq boss: sister splinter |  | Verified | ✓ |  |
| A2 | Arena 2 | Right Side | Arena | Swim OR Dash Left OR Clawline Left OR SharpDart OR Drifters Cloak OR Faydown Cloak OR easy Beast Crest pogo OR easy naked pogo |  | Verified | ✓ |  |
| A2 | Arena 2 | Arena | Right Side | ( Swim OR ( Cling Grip left AND Ledge grab Right ) OR Dash Right OR Clawline Right OR SharpDart OR Drifters Cloak OR Faydown Cloak OR easy Beast Crest pogo OR Easy Scuttlebrace OR easy naked pogo) AND prereq Boss: sister splinter |  | Verified | ✓ |  |
| A3 | Arena 3 | Top SIde | Arena | Easy Hunter Pogo OR Easy Beast Pogo OR Easy Architect Pogo OR ( Ledge Grab Left AND ( Medium Reaper Pogo OR Medium Shaman Pogo ) ) OR Dash Left OR Drifters Cloak OR Faydown Cloak OR Clawline Left OR easy Scuttlebrace OR Swim OR Sharpdart |  | Verified | ✓ |  |
| A3 | Arena 3 | Arena | Top SIde | ( Cling Grip Left OR Medium Scuttlebrace ) AND prereq Boss: sister splinter |  | Verified | ✓ |  |
| GF1 | Go Fish 1 | Right Side | Fishing Spot 1 | none (fishing) |  | Verified | ✓ |  |
| GF2 | Go Fish 2 | Arena | Fishing Spot 1 | defeat Boss Sister Splinter |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Boss: Sister Splinter | Arena | Combat Requirements |  | Verified | boss | ✓ |  |
| 2 | Splinterbark 1 | Arena | Can Miss (boss summon) |  | Verified | enemy | ✓ | Sistersplinter summon |
| 3 | Splinterbark 2 | Arena | Can Miss (boss summon) |  | Verified | enemy | ✓ | Sistersplinter summon |
| 4 | Fishing Spot 1 — Shellwood High | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Sister Splinter (Shellwood_18)](../00-annotations/shellwood/sister-splinter-connections.png)](../00-annotations/shellwood/sister-splinter-connections.png)

### Checks

[![Checks for Sister Splinter (Shellwood_18)](../00-annotations/shellwood/sister-splinter-checks.png)](../00-annotations/shellwood/sister-splinter-checks.png)

### Scene

[![Scene for Sister Splinter (Shellwood_18)](../00-annotations/shellwood/sister-splinter-scene.png)](../00-annotations/shellwood/sister-splinter-scene.png)

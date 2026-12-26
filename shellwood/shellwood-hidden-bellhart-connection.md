# Shellwood Hidden Bellhart Connection (Shellwood_15)

**Game ID:** Shellwood_15

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Left Exit Area | ✓ |
| S2 | Right Exit Area | ✓ |
| S3 | Pollip Spot | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | Left Exit Area | [Shellwood Sister Splinter Bench (Shellwood_01b)](shellwood-sister-splinter-bench.md) | MR | Clear Shellwood 15 Wall |  | Verified | ✓ |  |
| R | right1 | Right Exit Area | [Upper Bellhart (Belltown_04)](../bellhart/upper-bellhart.md) | LL | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RC | Room Crossing | Left Exit Area | Right Exit Area | Faydown Cloak OR Drifters Cloak OR Dash Right OR Clawline Right OR ( Sharpdart x 2 AND ledge grab right ) OR easy Beast Crest pogo OR Run Right OR medium naked pogo |  | Verified | ✓ | old logic: ( proficient movement AND sprint left). I think that one was wrong. |
| RC | Room Crossing | Right Exit Area | Left Exit Area | Faydown Cloak OR Drifters Cloak OR Dash left OR Clawline left OR Run Left OR (Sharpdart AND ledge grab left) OR easy Beast Crest pogo |  | Verified | ✓ |  |
| PA | Pollip Access | Left Exit Area | Pollip Spot | Break Wall Left |  | Verified | ✓ |  |
| PA | Pollip Access | Pollip Spot | Left Exit Area | Break Wall Right |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Pollip Heart Hidden Room | Pollip Spot | None |  | Verified | collectible | ✓ |  |
| 2 | Shellwood 15 Wall | Left Exit Area | Break Wall Left |  | Verified | blockade | ✓ |  |
| 3 | Shellwood Gnat Flying Armored 1 | Pollip Spot | None |  | Verified | enemy | ✓ |  |
| 4 | Splinter 1 | Right Exit Area | None |  | Verified | enemy | ✓ |  |
| 5 | Splinter 2 | Left Exit Area | Faydown Cloak OR Drifters Cloak OR Dash left OR Clawline left OR Sharpdart OR easy Beast Crest pogo OR Dash Right OR Clawline Right |  | Verified | enemy | ✓ |  |
| 6 | Void Mass 1 | Pollip Spot | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 7 | Shellwood Gnat 1 | Pollip Spot | defeat Shellwood Gnat Flying Armored 1 |  | Verified | enemy | ✓ | False positive invalid - activated by FSM upon flying armored gnat death |

## Room Images

### Connections

[![Connections for Shellwood Hidden Bellhart Connection (Shellwood_15)](../00-annotations/shellwood/shellwood-hidden-bellhart-connection-connections.png)](../00-annotations/shellwood/shellwood-hidden-bellhart-connection-connections.png)

### Checks

[![Checks for Shellwood Hidden Bellhart Connection (Shellwood_15)](../00-annotations/shellwood/shellwood-hidden-bellhart-connection-checks.png)](../00-annotations/shellwood/shellwood-hidden-bellhart-connection-checks.png)

### Scene

[![Scene for Shellwood Hidden Bellhart Connection (Shellwood_15)](../00-annotations/shellwood/shellwood-hidden-bellhart-connection-scene.png)](../00-annotations/shellwood/shellwood-hidden-bellhart-connection-scene.png)

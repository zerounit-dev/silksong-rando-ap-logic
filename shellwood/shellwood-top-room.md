# Shellwood Top Room (Shellwood_26)

**Game ID:** Shellwood_26

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Left Side | ✓ |
| S2 | Central Left | ✓ |
| S3 | Right Side | ✓ |
| S4 | Upper Area | ✓ |
| S5 | Pollip Room | ✓ |
| S6 | Central Upper | ✓ |
| S7 | Wood Wasp Area | ✓ |
| S8 | Fishing Spot 1 | ✓ |
| S9 | Fishing Spot 2 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | Left Side | [Cling Grip Room (Shellwood_10)](cling-grip-room.md) | UR | None |  | Verified | ✓ |  |
| F | bot1 | Right Side | [Sister Splinter (Shellwood_18)](sister-splinter.md) | C | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LW | Left Wall | Left Side | Central Left | Cling Grip Left OR Cling Grip Right OR Easy Scuttlebrace OR Faydown Cloak OR Silk Soar |  | Verified | ✓ |  |
| LW | Left Wall | Central Left | Left Side | Cling Grip Left OR Easy Scuttlebrace OR Faydown Cloak OR Silk Soar |  | Verified | ✓ |  |
| RW | Right Wall | Central Upper | Right Side | ( Swim AND ( CLing Grip Right OR Easy Scuttlebrace ) ) OR ( ( Clawline RIghT AND ( Cling Grip Right OR Medium Scuttlebrace ) AND ( Medium Pogo off Pond Skipper OR Easy damage boost OR Drifters Cloak OR Faydown Cloak OR Dash Right  ) ) ) OR ( Hard Shaman Pogo AND Hard Scuttlebrace ) |  | Verified | ✓ |  |
| RW | Right Wall | Right Side | Central Upper | ( ( Cling Grip Left OR Easy Scuttlebrace ) AND ( Swim OR ( Clawline Left AND ( Faydown Cloak OR Drifters Cloak OR Hard Shaman Pogo ) ) ) ) OR (medium [hunter,wanderer] voltwater pogo x 4 AND (cling grip left OR (faydown AND ledge grab left))) |  | Verified | ✓ |  |
| HS | Hidden Shaft | Pollip Room | Wood Wasp Area | clear Wood Wasp Hive  AND Silk Soar |  | Verified | ✓ | AND ( Swim AND ( Cling Grip Right OR ( Easy Scuttlebrace AND ( Hard Shaman Pogo OR Faydown Cloak ) ) ) ) |
| HS | Hidden Shaft | Wood Wasp Area | Pollip Room | clear Wood Wasp Hive |  | Verified | ✓ | AND ( Swim OR ( Clawline Left OR ( Easy Shaman Pogo AND Hard Scuttlebrace ) ) OR ( Medium pogo off wood wasp AND ( Dash left OR Drifters cloak ) AND Cling grip Right ) ) |
| CC | Central Shaft | Central Upper | Upper Area | Silk Soar OR Cling Grip Right OR Easy Scuttlebrace  OR (medium [hunter,wanderer] voltwater pogo x 1 AND faydown AND cling grip left) |  | Verified | ✓ | Voltvessel water pogo crusade was here 17/11 |
| CC | Central Shaft | Upper Area | Central Upper | None |  | Verified | ✓ |  |
| PH | Pollip Hole | Central Left | Pollip Room | Silk Soar OR ( Faydown Cloak AND ( Ledge Grab either OR Cling Grip either OR ( Easy air bind stall AND Easy Beast Pogo ) ) ) |  | Verified | ✓ |  |
| PH | Pollip Hole | Pollip Room | Central Left | None |  | Verified | ✓ |  |
| CL | Central Lake | Central Left | Central Upper | ( Swim AND ( Cling Grip Right OR Cling Grip Left OR Easy Scuttlebrace ) ) OR ( Clawline Right AND ( Faydown Cloak OR Cling Grip Right OR Easy Scuttlebrace ) ) OR ( Sprint Right AND Cling Grip Right AND ( Dash Right OR Faydown Cloak OR Drifters Cloak OR Easy Beast Pogo ) ) OR medium [hunter,wanderer] voltwater pogo x 2 OR cbt wanderer voltwater pogo x 1 |  | Verified | ✓ | Voltvessel water pogo crusade was here 17/11 |
| CL | Central Lake | Central Upper | Central Left | Clawline Left OR Drifters Cloak OR Swim OR ( Sprint Left AND ( Easy Hunter pogo OR Easy Beast Pogo OR Dash Left OR Faydown Cloak OR Easy Scuttlebrace ) ) |  | Verified | ✓ |  |
| DU | LE stupid forgot you can go under | Central Left | Right Side | Swim AND ( Cling grip right OR Easy Scuttlebrace OR ( Easy pogo off pond skipper AND Faydown Cloak AND ( Ledge grab right OR Easy reaper pogo OR Easy shaman pogo OR Easy air bind stall OR easy plasmium stall ) ) OR ( Medium pogo off splinterbark AND Faydown ) ) |  | Verified | ✓ |  |
| DU | LE stupid forgot you can go under | Right Side | Central Left | Swim AND (silk soar OR faydown OR cling grip left OR scuttlebrace OR (rosary cannon pogo AND (ledge grab left OR cling grip right))) |  | Verified | ✓ |  |
| WW | Wood Wasp Access | Upper Area | Wood Wasp Area | Break Wall Left AND (  Swim  OR Clawline Left x 2 OR ( Clawline Left x 1 AND Dash Left ) OR Hard Shaman Scuttle Slide OR ( Medium Pogo Off Wood Wasp AND ( Dash Left OR Drifters ) AND Cling Grip Right ) ) |  | Verified | ✓ |  |
| WW | Wood Wasp Access | Wood Wasp Area | Upper Area | Break Wall Right AND (  Hard Shaman Scuttle Slide  OR ( Swim AND ( Cling Grip Right OR ( Faydown AND Easy Scuttlebrace ) ) ) OR ( Clawline Right AND Cling Grip Right ) OR ( Medium Pogo Off Wood Wasp AND Cling Grip Right ) ) |  | Verified | ✓ | slight rework here - probably has more movement options which will only become relevant with blockade rando - hero, 12/6 |
| GF1 | go fish 1 | Central Left | Fishing Spot 2 | none (fishing) |  | Verified | ✓ |  |
| GF2 | go fish 2 | Right Side | Fishing Spot 2 | none (fishing) |  | Verified | ✓ |  |
| GF3 | go fish 3 | Upper Area | Fishing Spot 1 | none (fishing) |  | Verified | ✓ | not sure if you can fish from the upper ledge here or not, probably doesn't matter because the same fish are available down below, you can fish here |
| GF4 | go fish 4 | Wood Wasp Area | Fishing Spot 1 | clear Wood Wasp Hive |  | Verified | ✓ | included for completeness |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Pollip Heart #4 | Pollip Room | None |  | Verified | collectible | ✓ |  |
| 2 | Rosary cache: Shellwood Top Room | Right Side | Faydown Cloak OR Silk Soar OR Easy Scuttlebrace OR ( Cling Grip Left AND CLing Grip RIght ) |  | Verified | resource | ✓ |  |
| 3 | Resting Site: Shellwood | Right Side | prereq THE A Vassal Lost Wish Promised |  | Verified | event | ✓ |  |
| 4 | Wood Wasp Hive | Wood Wasp Area | break wall left |  | Verified | spawner | ✓ | spawns wood wasps endlessly |
| 5 | Wood Wasp 1 | Wood Wasp Area | Invalid (spawned by wood wasp hive) |  | Verified | enemy |  |  |
| 6 | Wood Wasp 2 | Wood Wasp Area | Invalid (spawned by wood wasp hive) |  | Verified | enemy |  |  |
| 7 | Wood Wasp 3 | Wood Wasp Area | Invalid (spawned by wood wasp hive) |  | Verified | enemy |  |  |
| 8 | Wood Wasp 4 | Wood Wasp Area | None |  | Verified | enemy | ✓ |  |
| 9 | Wood Wasp 5 | Wood Wasp Area | None |  | Verified | enemy | ✓ |  |
| 10 | Pond Skipper 1 | Central Left | None |  | Verified | enemy | ✓ |  |
| 11 | Pond Skipper 2 | Central Left | None |  | Verified | enemy | ✓ |  |
| 12 | Splinterbark 1 | Upper Area | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 13 | Splinterbark 2 | Upper Area | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 14 | Void Mass 1 | Upper Area | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 15 | Splinterbark 3 | Upper Area | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 16 | Splinterbark 4 | Upper Area | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 17 | Shellwood Gnat 1 | Upper Area | Invalid |  | Verified | enemy |  | Disabled; no activation found.  Attached to the Pond Skipper, but the FSM never activates it. |
| 18 | Shellwood Gnat 2 | Upper Area | Invalid |  | Verified | enemy |  | Disabled; no activation found.  Attached to the Pond Skipper, but the FSM never activates it. |
| 19 | Fishing Spot 1 — Shellwood High | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 20 | Fishing Spot 2 — Shellwood High | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Shellwood Top Room (Shellwood_26)](../00-annotations/shellwood/shellwood-top-room-connections.png)](../00-annotations/shellwood/shellwood-top-room-connections.png)

### Checks

[![Checks for Shellwood Top Room (Shellwood_26)](../00-annotations/shellwood/shellwood-top-room-checks.png)](../00-annotations/shellwood/shellwood-top-room-checks.png)

### Scene

[![Scene for Shellwood Top Room (Shellwood_26)](../00-annotations/shellwood/shellwood-top-room-scene.png)](../00-annotations/shellwood/shellwood-top-room-scene.png)

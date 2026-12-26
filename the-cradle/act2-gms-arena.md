# ACT2 GMS Arena (Cradle_03)

**Game ID:** Cradle_03

**Contributors:** Pyxl, Hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Bottom | ✓ |
| S2 | Shell Shard Ledge | ✓ |
| S3 | Arena | ✓ |
| S4 | Platform 1 | ✓ |
| S5 | Platform 2 | ✓ |
| S6 | Platform 3 | ✓ |
| S7 | Platform 4 | ✓ |
| S8 | Below Arena | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left2 | Bottom | [Act2 Cradle Left Shaft (Cradle_02)](act2-cradle-left-shaft.md) | UR | None |  | Verified | ✓ | None |
| R | right2 | Bottom | [Terminus Ventrica (Tube_Hub)](terminus-ventrica.md) | UL | None |  | Verified | ✓ | None |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SO1 | Soar 1 | Bottom | Platform 4 | silk soar |  | Verified | ✓ |  |
| SO2 | Soar 2 | Bottom | Shell Shard Ledge | silk soar |  | Verified | ✓ |  |
| A1 | Ascend 1 | Bottom | Platform 1 | faydown OR cling grip either OR (clawline left AND ledge grab left AND (drifters OR run left OR dash left OR sharpdart)) OR (easy scuttlebrace AND (easy shaman pogo OR medium stepjump)) |  | Verified | ✓ |  |
| A2 | Ascend 2 | Platform 1 | Platform 2 | ledge grab right OR cling grip right OR faydown OR easy scuttlebrace OR medium shaman pogo OR hard delvers drill stall |  | Verified | ✓ |  |
| A3 | Ascend 3 | Platform 2 | Platform 3 | (cling grip left AND (clawline left 2 OR drifters OR (proficient movement AND (dash left OR sharpdart) AND cling grip right (don't pogo of spikes!)))) OR  (faydown AND (cling grip either OR scuttlebrace OR grogo (just once mid-air)))  OR (medium scuttlebrace AND (clawline left 2 OR sharpdart 2 OR medium shaman pogo OR hard reaper pogo)) |  | Verified | ✓ |  |
| A4 | Ascend 4 | Platform 3 | Platform 4 | faydown OR clawline right OR sharpdart OR   (run right AND (ledge grab right OR cling grip right OR easy shaman pogo OR easy scuttlebrace)) OR  (drifters AND (ledge grab left OR cling grip left OR easy shaman pogo)) |  | Verified | ✓ | fun fact - you can't use scuttlebrace after drifters |
| STS | Shard Tool Snipe +more | Platform 2 | Shell Shard Ledge | scuttlebrace OR cling grip right OR (faydown AND (ledge grab right OR easy shaman pogo))  OR hard curveclaw use |  | Verified | ✓ |  |
| SHR | Shard Horizontal | Platform 3 | Shell Shard Ledge | drifters OR clawline right OR (sharpdart AND ledge grab right) |  | Verified | ✓ | if in STS, skipped |
| SDR | Shard Drop | Platform 4 | Shell Shard Ledge | faydown OR dash right OR sharpdart OR easy [naked,hunter,beast, architect,shaman] pogo |  | Verified | ✓ | if in STS/SHR, skipped |
| A5 | Ascend 5 | Platform 4 | Below Arena | spike pogo OR (proficient movement AND cling grip left AND dash left) OR silk soar (you can spike pogo, soaring cloakless was disabled) |  | Verified | ✓ | yay, spike pogo |
| A6 | Ascend 6 | Below Arena | Arena | silk soar OR cling grip either OR scuttlebrace  (don't look down)  OR (faydown AND grogo (hug the right wall. You can do this twice in a row in a dozen tries consistently)) |  | Verified | ✓ | please give me vod of stepjump faydown double heal beast please I beg  Until then don't plando cling grip without scuttle logic okay and silk soar begone okay???   ...or grogo. Warned ya |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Shell Shard Cache: Cradle #1 | Shell Shard Ledge | None |  | Verified | resource | ✓ |  |
| 2 | Boss: Grand Mother Silk | Arena | Combat Requirements |  | Verified | boss | ✓ |  |

## Notes

Overhauled, old logic was archived, Dec 23 2026 
Logic is compatible only with 0.6.2+ versions - that's because from this point onward, leaving and entering this room resets all platforms!

## Room Images

### Connections

[![Connections for ACT2 GMS Arena (Cradle_03)](../00-annotations/the-cradle/act2-gms-arena-connections.png)](../00-annotations/the-cradle/act2-gms-arena-connections.png)

### Checks

[![Checks for ACT2 GMS Arena (Cradle_03)](../00-annotations/the-cradle/act2-gms-arena-checks.png)](../00-annotations/the-cradle/act2-gms-arena-checks.png)

### Scene

[![Scene for ACT2 GMS Arena (Cradle_03)](../00-annotations/the-cradle/act2-gms-arena-scene.png)](../00-annotations/the-cradle/act2-gms-arena-scene.png)

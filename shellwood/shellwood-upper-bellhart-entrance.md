# Shellwood Upper Bellhart Entrance (Shellwood_13)

**Game ID:** Shellwood_13

**Contributors:** Pyxl, Hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Left Pond | ✓ |
| S2 | Right Pond | ✓ |
| S3 | Bell Ledge | ✓ |
| S4 | Upper Area | ✓ |
| S5 | Right Exit Area | ✓ |
| S6 | Upper left exit | ✓ |
| S7 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UL | left1 | Upper left exit | [Sister Splinter (Shellwood_18)](sister-splinter.md) | R | None |  | Verified | ✓ |  |
| R | right1 | Right Exit Area | [Upper Bellhart (Belltown_04)](../bellhart/upper-bellhart.md) | UL | None |  | Verified | ✓ |  |
| LL | left2 | Left Pond | [Shellwood Sister Splinter Bench (Shellwood_01b)](shellwood-sister-splinter-bench.md) | UR | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BL | Bell Ledge | Bell Ledge | Upper Area | None |  | Verified | ✓ |  |
| BL | Bell Ledge | Upper Area | Bell Ledge | Cling Grip Right OR Faydown Cloak OR Silk soar OR Scuttlebrace  OR silk soar x 1 (...) |  | Verified | ✓ |  |
| PO | Pond | Left Pond | Right Pond | Swim OR Clawline right OR (Drifter's Cloak AND (Faydown Cloak OR Hard shaman pogo OR (Sprint right AND Dash right ) OR (Sharpdart AND Ledge Grab right ))) OR (Faydown Cloak AND Sharpdart AND (Dash right OR easy Beast Crest pogo )) OR medium [hunter,wanderer] voltwater pogo OR (faydown AND medium beast pogo AND run) |  | Verified | ✓ | Voltvessel water pogo crusade was here 17/11 |
| PO | Pond | Right Pond | Left Pond | Swim OR ( Clawline right AND ( Ledge Grab right OR Dash right OR Sharpdart OR easy beast Crest pogo OR Faydown Cloak ) ) OR ( Sprint right AND ( ( Sharpdart AND Dash right ) OR ( Sharpdart AND easy Beast Crest pogo ) OR ( Faydown Cloak AND Drifters Cloak ) OR ( Sharpdart AND Drifters Cloak) OR ( Faydown Cloak AND Sharpdart ) ) ) |  | Verified | ✓ | non-crest-dependent voltvessel stall from above discourages writing useless voltwater pogo logic here  useless syntax here - PD drops are more efficient -Hutyrix 11/22/26 |
| PL | Platforms | Upper Area | Right Pond | None |  | Verified | ✓ |  |
| PL | Platforms | Right Pond | Upper Area | Ledge Grab Left OR Ledge Grab Right OR Dash Right OR Dash Left OR Faydown Cloak OR Cling Grip Right OR Cling Grip Left OR Silk soar OR Easy Shaman Pogo |  | Verified | ✓ |  |
| BB | Break Bell Walls | Bell Ledge | Right Exit Area | Break Wall Right |  | Verified | ✓ |  |
| BB | Break Bell Walls | Right Exit Area | Bell Ledge | Break Wall Left |  | Verified | ✓ |  |
| AAA | top left | Upper Area | Upper left exit | ((( Easy [Hunter,beast] Crest pogo OR easy naked pogo OR medium Architect Crest pogo ) AND Ledge Grab left ) OR ( Medium air bind Stall AND ( medium Reaper Crest pogo OR Hard Shaman Crest pogo OR easy Wanderer Crest pogo OR hard Witch Crest pogo ) ) ) OR Clawline left OR Dash left  OR Drifter's Cloak OR Faydown Cloak OR Sharpdart |  | Verified | ✓ |  |
| AAA | top left | Upper left exit | Upper Area | dash right OR clawline right x 1 OR drifters OR faydown OR sharpdart x 1 OR easy [hunter,reaper,beast,architect] pogo OR (medium [wanderer,witch,shaman] pogo AND ledge grab right) OR easy naked pogo OR easy [thread storm, parry, rune rage, pale nails, flea brew, voltvessels, plasmium, flintslate] stall x 1 OR easy [wanderer,witch] heal stall OR hard [witch,shaman] pogo OR cbt wanderer pogo |  | Verified | ✓ | old logic: none  almost impossible with wanderer, hard with witch and shaman  created 22/11 by Hutyrix |
| PD | Pond Drop | Upper Area | Left Pond | clawline left x 1 OR dash left OR drifters OR sharpdart x 1 OR faydown OR easy [beast,architect] pogo OR easy flea brew stall x 2 OR easy plasmium stall x 3 OR medium hunter pogo OR medium voltvessels stall x 2 OR medium flintslate stall x 5 OR medium [hunter,wanderer] voltwater pogo x 1 OR medium [thread storm,parry,pale nails] stall x 3 OR (ledge grab left AND (medium [thread storm,parry,pale nails] stall x 2)) OR easy naked pogo |  | Verified | ✓ | You can always reach first platform from upper area. Refined 22/11/26 |
| PD | Pond Drop | Left Pond | Upper Area | cbt bind stall AND clawline right x 2 AND cbt wanderer voltwater pogo x 2 |  | Verified | ✓ | One random cursed syntax to make this bidirectional. It will be required for someone someday ~Hutyrix 17/11/26 |
| GF1 | go fish 1 | Left Pond | Fishing Spot 1 | None (Fishing) |  | Verified | ✓ |  |
| GF2 | go fish 2 | Right Pond | Fishing Spot 1 | None (Fishing) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Shard Bundle: Shellwood | Upper Area | Silk Soar OR ( ( Cling Grip Left OR Scuttlebrace ) AND ( Faydown Cloak OR ( ( Cling Grip Right OR Faydown Cloak OR Silk soar OR Scuttlebrace ) AND ( Drifters Cloak OR Clawline Left OR ( Dash Left AND Sprint Left ) OR Sharpdart OR (Sprint left AND Easy Beast pogo AND ( medium air bind stall OR medium flea brew stall OR medium plasmium phial stall OR Medium flintslate stall) ) ) )  ) ) |  | Verified | collectible | ✓ |  |
| 2 | Fishing Spot 1 — Shellwood High | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

Need to add more subrooms

## Room Images

### Connections

[![Connections for Shellwood Upper Bellhart Entrance (Shellwood_13)](../00-annotations/shellwood/shellwood-upper-bellhart-entrance-connections.png)](../00-annotations/shellwood/shellwood-upper-bellhart-entrance-connections.png)

### Checks

[![Checks for Shellwood Upper Bellhart Entrance (Shellwood_13)](../00-annotations/shellwood/shellwood-upper-bellhart-entrance-checks.png)](../00-annotations/shellwood/shellwood-upper-bellhart-entrance-checks.png)

### Scene

[![Scene for Shellwood Upper Bellhart Entrance (Shellwood_13)](../00-annotations/shellwood/shellwood-upper-bellhart-entrance-scene.png)](../00-annotations/shellwood/shellwood-upper-bellhart-entrance-scene.png)

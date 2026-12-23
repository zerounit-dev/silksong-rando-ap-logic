# Gamorga Basement (Bay_Island_Basement)

**Game ID:** Bay_Island_Basement

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Top | ✓ |
| S2 | Little chud | ✓ |
| S3 | Big chud | ✓ |
| S4 | Upper Lore | ✓ |
| S5 | Top platform | ✓ |
| S6 | Bench Room | ✓ |
| S7 | Lower Lore | ✓ |
| S8 | Bottom Lore | ✓ |
| S9 | Plasmussyax | ✓ |
| S10 | Escape hallway | ✓ |
| S11 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left2 | Escape hallway | [Escape from Gamorga (Bay_Island_Basement_03)](escape-from-gamorga.md) | R | None |  | Verified | ✓ |  |
| R | right1 | Bench Room | [Gamorga Basement (Bay_Island_Basement)](gamorga-basement.md) | R | Invalid |  | Verified | ✓ | No transition hitbox for this, made it lead back on itself so it being empty doesnt piss me off |
| T | top1 | Top | [Gamorga Island (Bay_Island)](gamorga-island.md) | B | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LC | Little Chud | Top | Little chud | None |  | Verified | ✓ |  |
| LC | Little Chud | Little chud | Top | Cling grip right OR silk soar OR scuttlebrace |  | Verified | ✓ |  |
| BC | Big Chud | Little chud | Big chud | None |  | Verified | ✓ |  |
| BC | Big Chud | Big chud | Little chud | Cling grip left OR silk soar OR ( easy pogo off stalking tokk AND faydown cloak ) OR scuttlebrace |  | Verified | ✓ |  |
| GT | Game theory | Big chud | Upper Lore | None |  | Verified | ✓ |  |
| GT | Game theory | Upper Lore | Big chud | faydown cloak OR silk soar OR ( ( easy silkshot original stall OR ledge grab left OR cling grip left OR easy shaman pogo OR easy seafarer pogo OR easy pale nails stall OR easy plasmium stall OR easy delvers drill stall OR easy flea brew stall OR easy air bind stall OR easy voltvessels stall OR easy scuttlebrace OR easy silkspear stall OR easy thread storm stall OR clawline left OR sharpdart OR easy rune rage stall OR easy beast pogo ) AND ( ledge grab right OR cling grip right OR ( cling grip left AND ( clawline right OR dash right OR easy delvers drill stall OR easy seafarer pogo OR easy thread storm stall OR easy air bind stall OR easy rune rage stall OR easy plasmium stall OR easy flintslate stall x 2 OR easy voltvessels stall OR easy cross stitch stall OR easy pale nails stall OR  drifters cloak OR easy beast pogo OR easy wanderer charge OR easy reaper charge OR easy witch charge OR architect attack right OR easy shaman pogo ) ) ) AND ( ledge grab either OR cling grip either OR easy shaman pogo OR easy plasmium stall OR easy seafarer pogo OR easy delvers drill stall OR easy voltvessels stall ) ) |  | Verified | ✓ | LOREEEEE |
| DR | Drop | Upper Lore | Top platform | None |  | Verified | ✓ |  |
| DR | Drop | Top platform | Upper Lore | silk soar OR scuttlebrace OR cling grip either |  | Verified | ✓ |  |
| BE | Bench | Top platform | Bench Room | None |  | Verified | ✓ |  |
| BE | Bench | Bench Room | Top platform | ( ( sprint left OR dash left OR drifters cloak OR faydown cloak OR silk soar OR clawline left OR sharpdart OR ( cling grip left AND ( easy shaman pogo OR easy air bind stall OR easy flea brew stall OR easy rune rage stall OR easy voltvessels stall x 2 ) ) ) AND ( Cling grip left OR scuttlebrace OR ( Faydown cloak AND ( cling grip right OR ledge grab right ) ) OR silk soar ) AND ( ledge grab left OR cling grip left OR silk soar OR faydown cloak ) ) |  | Verified | ✓ |  |
| DR3 | Drop3 | Bench Room | Lower Lore | None |  | Verified | ✓ |  |
| DR3 | Drop3 | Lower Lore | Bench Room | Ledge grab left OR silk soar OR faydown cloak OR cling grip left |  | Verified | ✓ |  |
| LOR | Loremaxxing | Lower Lore | Bottom Lore | None |  | Verified | ✓ |  |
| LOR | Loremaxxing | Bottom Lore | Lower Lore | cling grip left OR silk soar OR ( faydown cloak AND ( Cling grip right OR ledge grab right OR scuttlebrace ) ) |  | Verified | ✓ |  |
| BW | Blue whale | Bottom Lore | Plasmussyax | prereq Gamorga Breakable Floor 1 AND prereq Gamorga Breakable Floor 2 AND prereq Gamorga Breakable Floor 3 |  | Verified | ✓ |  |
| ES | Escape | Plasmussyax | Escape hallway | ( ledge grab left OR faydown cloak OR easy [hunter,wanderer,seafarer] voltvessels water pogo ) AND prereq gamorga escape wall |  | Verified | ✓ |  |
| ES | Escape | Escape hallway | Plasmussyax | prereq gamorga escape wall |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Gamorga Basement Bench | Bench Room | None |  | Verified | bench | ✓ | Potentially missable, rechecking once escape sequence is done |
| 2 | Gamorga Basement Upper Lore | Upper Lore | None |  | Verified | lore | ✓ | Potentially missable, rechecking once escape sequence is done |
| 3 | Gamorga Basement Middle Lore | Lower Lore | None |  | Verified | lore | ✓ | Potentially missable, rechecking once escape sequence is done |
| 4 | Gamorga Basement Lower Lore | Bottom Lore | None |  | Verified | lore | ✓ | This one isnt missable since its required to open the floor |
| 5 | Gamorga Basement Lifeblood Cocoon | Bench Room | None |  | Verified | resource | ✓ | Potentially missable, rechecking once escape sequence is done |
| 6 | Gamorga Breakable Floor 1 | Bottom Lore | prereq Gamorga Basement Lower Lore |  | Verified | blockade | ✓ | Breaks instantly on that |
| 7 | Gamorga Breakable Floor 2 | Bottom Lore | prereq Gamorga Breakable Floor 1 |  | Verified | blockade | ✓ |  |
| 8 | Gamorga Breakable Floor 3 | Bottom Lore | prereq Gamorga Breakable Floor 2 |  | Verified | blockade | ✓ |  |
| 9 | Gamorga escape wall | Plasmussyax | prereq plasmalax boss fight |  | Verified | blockade | ✓ |  |
| 10 | Plasmalax Boss Fight | Plasmussyax | Combat requirements |  | Verified | boss | ✓ | FSM Boolean flags: blueWhale_encountered |
| 11 | Stalking Tokk 1 | Big chud | None |  | Verified | enemy | ✓ | Spawn conditions: BaySubmersibleDidFirstTravel=false  Potentially missable, rechecking once escape sequence is done |
| 12 | Creeping Tokk 1 | Upper Lore | None |  | Verified | enemy | ✓ | Spawn conditions: BaySubmersibleDidFirstTravel=false  Potentially missable, rechecking once escape sequence is done |
| 13 | Creeping Tokk 2 | Little chud | None |  | Verified | enemy | ✓ | Spawn conditions: BaySubmersibleDidFirstTravel=false  Potentially missable, rechecking once escape sequence is done |
| 14 | Fishing Spot 1 — Bay Blue Island Basement | Fishing Spot 1 | ( go fishing OR go plasmium fishing ) AND Invalid | TODO | Verified | reelbugs | ✓ | you lose access to this after plasmalax |

## Room Images

### Connections

[![Connections for Gamorga Basement (Bay_Island_Basement)](../00-annotations/undersea/gamorga-basement-connections.png)](../00-annotations/undersea/gamorga-basement-connections.png)

### Checks

[![Checks for Gamorga Basement (Bay_Island_Basement)](../00-annotations/undersea/gamorga-basement-checks.png)](../00-annotations/undersea/gamorga-basement-checks.png)

### Scene

[![Scene for Gamorga Basement (Bay_Island_Basement)](../00-annotations/undersea/gamorga-basement-scene.png)](../00-annotations/undersea/gamorga-basement-scene.png)

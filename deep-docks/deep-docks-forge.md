# Deep Docks Forge (Room_Forge)

**Game ID:** Room_Forge

**Contributors:** herounit,Rebel, Gallos

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | left entrance | ✓ |
| S2 | right area | ✓ |
| S3 | gauntlet | ✓ |
| S4 | forge daughter | ✓ |
| S5 | right exit platform | ✓ |
| S6 | hidden left room | ✓ |
| S7 | ive been in this pool more than i would like to admit | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C | top1 | left entrance | [Deep Docks Lace Intro (Bone_East_12)](deep-docks-lace-intro.md) | F | Open Airlock Up |  | Verified | ✓ |  |
| L | left1 | left entrance | [Deep Docks Lower West Shaft (Dock_04)](deep-docks-lower-west-shaft.md) | UR | none |  | Verified | ✓ |  |
| R | right1 | right exit platform | [Deep Docks Chains West (Dock_02)](deep-docks-chains-west.md) | UL | activate Deep Docks Forge Door |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DS | door switch | left entrance | forge daughter | activate gate switch forge |  | Verified | ✓ |  |
| DS | door switch | forge daughter | left entrance | activate gate switch forge |  | Verified | ✓ |  |
| GL | gauntlet left | left entrance | gauntlet | none |  | Verified | ✓ |  |
| GL | gauntlet left | gauntlet | left entrance | clear Forge Battle |  | Verified | ✓ |  |
| GR | gauntlet right | right area | gauntlet | none |  | Verified | ✓ |  |
| GR | gauntlet right | gauntlet | right area | clear Forge Battle |  | Verified | ✓ |  |
| GC | gauntlet upper | forge daughter | gauntlet | clear Forge Battle AND open airlock either |  | Verified | ✓ |  |
| GC | gauntlet upper | gauntlet | forge daughter | Clear Forge Battle AND ( open airlock up AND (ledge grab either OR faydown OR cling grip either OR easy [beast,shaman,seafarer] pogo OR easy scuttlebrace OR medium air heal stall OR easy [flea brew, plasmium, voltvessels] stall OR medium delvers drill stall OR (proficient movement AND easy [architect,reaper,witch] pogo))) |  | Verified | ✓ |  |
| RJ | running jump | right area | right exit platform | Sprint OR Faydown Cloak OR Clawline right OR Sharpdart OR easy Scuttlebrace OR Drifter's Cloak OR Easy Beast Pogo OR (((Dash right OR (Medium Hunter Pogo AND Cling Grip left) OR Medium [Voltvessels, plasmium] Stall OR Easy Architect Charge OR (Flea Brew AND Easy Flea Brew Stall)) AND (Ledge Grab right OR Cling Grip right))) OR (Flea Brew AND Medium Flea Brew Stall AND Medium air Heal Stall) OR (Easy Architect Pogo AND Cling Grip left) OR  (dash right AND (proficient movement OR cling grip left)) |  | Verified | ✓ |  |
| RJ | running jump | right exit platform | right area | run OR Drifter's Cloak OR  Dash left OR Faydown Cloak OR Clawline left OR Sharpdart OR Easy [Beast, Hunter, Architect] Pogo OR Easy [Voltvessels, Flintslate, plasmium] Stall OR Flea Brew OR Medium air Heal Stall |  | Verified | ✓ |  |
| EHD | Hidden Room | left entrance | hidden left room | Ledge Grab left OR Cling Grip left OR easy Scuttlebrace OR Faydown Cloak OR Silk Soar OR Easy Beast Charge  OR easy [hunter,wanderer, reaper,beast,architect, witch,shaman] pogo OR easy naked pogo OR easy [voltvessels,plasmium] stall |  | Verified | ✓ | background pogo :D |
| EHD | Hidden Room | hidden left room | left entrance | Nothing. (Fall) |  | Verified | ✓ |  |
| GF1 | go fish 1 | right area | ive been in this pool more than i would like to admit | none (fishing) |  | Verified | ✓ |  |
| GF2 | go fish 2 | right exit platform | ive been in this pool more than i would like to admit | none (fishing) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Deep Docks - Forge daughter's bone scraps | left entrance | clear Forge Wall |  | Verified | collectible | ✓ |  |
| 2 | Deep Docks - Fossilized bones found by Ballow | hidden left room | none |  | Verified | collectible | ✓ | shard bundle |
| 3 | silkshot forge daughter | forge daughter | have Ruined Tool AND (Spend 1 Craftmetals OR prereq Silkshot Original IN Mount Fay Peak Bench OR prereq Twelfth Architect: Silkshot IN Underworks Twelfth Architect) |  | Verified | collectible | ✓ | forge daughter shop  Hutyrix added some logic here, shouldn't change a thing, attempt to fix craftmetal softlocks |
| 4 | sting shard | forge daughter | Spend 1 Craftmetals |  | Verified | collectible | ✓ | forge daughter shop |
| 5 | magma bell | forge daughter | Spend 1 Craftmetals |  | Verified | collectible | ✓ | forge daughter shop |
| 6 | crafting kit forge daughter | forge daughter | none |  | Verified | collectible | ✓ | forge daughter shop |
| 7 | readable lore tablet forge | left entrance | open airlock left |  | Verified | lore | ✓ |  |
| 8 | gate switch forge | forge daughter | none |  | Verified | switch | ✓ |  |
| 9 | Forge Wall | left entrance | Break Wall Left |  | Verified | blockade | ✓ |  |
| 10 | Forge bench | forge daughter | Nothing. |  | Verified | bench | ✓ |  |
| 11 | Ballow Move to Control Room | forge daughter | Act 3 |  | Verified | event | ✓ |  |
| 12 | Deep Docks Forge Door | right exit platform | Have Simple Key Deep Docks |  | Verified | lock | ✓ |  |
| 13 | I've Been In This Pool More Than I Would Like To Admit — Lava Dock Mid | ive been in this pool more than i would like to admit | go lava fishing |  | Verified | reelbugs | ✓ |  |
| 14 | Lavabound Beast Shard | ive been in this pool more than i would like to admit | go lava fishing |  | Verified | collectible | ✓ | one-off fishable |
| 15 | Forge Battle | gauntlet | Combat Requirements |  | Verified | gauntlet | ✓ |  |
| 16 | Smokerock Sifter 1 | gauntlet | none |  | Verified | enemy | ✓ |  |
| 17 | Flintstone Flyer 1 | gauntlet | none |  | Verified | enemy | ✓ |  |
| 18 | Flintstone Flyer 2 | gauntlet | none |  | Verified | enemy | ✓ |  |
| 19 | Flintstone Flyer 3 | gauntlet | none |  | Verified | enemy | ✓ |  |
| 20 | Smokerock Sifter 2 | gauntlet | none |  | Verified | enemy | ✓ |  |
| 21 | Flintstone Flyer 4 | gauntlet | none |  | Verified | enemy | ✓ |  |
| 22 | Smelt Shoveller 1 | gauntlet | none |  | Verified | enemy | ✓ |  |
| 23 | Smokerock Sifter 3 | gauntlet | none |  | Verified | enemy | ✓ |  |
| 24 | Smelt Shoveller 2 | gauntlet | none |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Deep Docks Forge (Room_Forge)](../00-annotations/deep-docks/deep-docks-forge-connections.png)](../00-annotations/deep-docks/deep-docks-forge-connections.png)

### Checks

[![Checks for Deep Docks Forge (Room_Forge)](../00-annotations/deep-docks/deep-docks-forge-checks.png)](../00-annotations/deep-docks/deep-docks-forge-checks.png)

### Scene

[![Scene for Deep Docks Forge (Room_Forge)](../00-annotations/deep-docks/deep-docks-forge-scene.png)](../00-annotations/deep-docks/deep-docks-forge-scene.png)

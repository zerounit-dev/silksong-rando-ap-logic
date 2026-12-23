# Deep Docks Lace Intro (Bone_East_12)

**Game ID:** Bone_East_12

**Contributors:** herounit,Rebel, Gallos

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | left area | ✓ |
| S2 | switch platform | ✓ |
| S3 | boss arena | ✓ |
| S4 | right area | ✓ |
| S5 | crucible lake | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | left area | [Deep Docks Map Shop (Bone_East_01)](deep-docks-map-shop.md) | LR | none |  | Verified | ✓ |  |
| R | right1 | right area | [Deep Docks Bellshrine (Bellshrine_05)](deep-docks-bellshrine.md) | L | none |  | Verified | ✓ |  |
| F | bot1 | left area | [Deep Docks Forge (Room_Forge)](deep-docks-forge.md) | C | Open Airlock Down |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SP | lever platform jump | left area | switch platform | easy Scuttlebrace OR Faydown Cloak OR Silk Soar OR Easy Beast Charge OR ((Ledge Grab either OR Cling Grip either OR easy [shaman,seafarer] pogo OR medium delvers drill stall) AND (run OR Drifter's Cloak  OR Clawline right OR Sharpdart OR Medium Voltvessels Stall OR Easy Architect Charge OR easy beast pogo OR medium plasmium stall x 3)) OR (Flea Brew AND Easy Flea Brew Stall x  2) OR ((ledge grab right OR cling grip right) AND dash right) OR (cling grip left AND medium air heal stall AND ledge grab right AND proficient movement) |  | Verified | ✓ |  |
| SP | lever platform jump | switch platform | left area | none (falling) |  | Verified | ✓ |  |
| BL | boss arena left | left area | boss arena | activate gate switch lace |  | Verified | ✓ |  |
| BL | boss arena left | boss arena | left area | activate gate switch lace AND defeat lace 1 boss fight |  | Verified | ✓ |  |
| BR | boss arena right | boss arena | right area | defeat lace 1 boss fight |  | Verified | ✓ |  |
| BR | boss arena right | right area | boss arena | defeat lace 1 boss fight |  | Verified | ✓ |  |
| GF | go fish | boss arena | crucible lake | defeat lace 1 boss fight |  | Verified | ✓ | fishing is way more fun when you don't got a lace in your ear |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | gate switch lace | switch platform | none |  | Verified | switch | ✓ |  |
| 2 | lace 1 boss fight | boss arena | Combat Requirements |  | Verified | enemy | ✓ | Spawn conditions: defeatedLace1=false, laceLeftDocks=false, encounteredLace1Grotto=false, visitedCitadel=false FSM Boolean flags: encounteredLace1, encounteredLace1Grotto, hasWalljump |
| 3 | Crucible Lake — Lava Dock High | crucible lake | go lava fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Deep Docks Lace Intro (Bone_East_12)](../00-annotations/deep-docks/deep-docks-lace-intro-connections.png)](../00-annotations/deep-docks/deep-docks-lace-intro-connections.png)

### Checks

[![Checks for Deep Docks Lace Intro (Bone_East_12)](../00-annotations/deep-docks/deep-docks-lace-intro-checks.png)](../00-annotations/deep-docks/deep-docks-lace-intro-checks.png)

### Scene

[![Scene for Deep Docks Lace Intro (Bone_East_12)](../00-annotations/deep-docks/deep-docks-lace-intro-scene.png)](../00-annotations/deep-docks/deep-docks-lace-intro-scene.png)

# Exhaust Organ Exterior (Dust_09)

**Game ID:** Dust_09

**Contributors:** Herchey and the Forgotten Contributor. Crow?

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | middle platform | ✓ |
| S2 | left platform | ✓ |
| S3 | right platform | ✓ |
| S4 | upper door plat | ✓ |
| S5 | flea hall plat | ✓ |
| S6 | Fishing Spot 1 | ✓ |
| S7 | Fishing Spot 2 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UD | up door | upper door plat | [Exhaust Organ Interior (Organ_01)](exhaust-organ-interior.md) | ML | none |  | Verified | ✓ | makred as unsafe, ER has other problem with this connection: you can enter mist from the wrong side, fall, and enter sinner's road. It isn't itemless; depends on mist rooms if naked |
| LD | low door | middle platform | [Exhaust Organ Interior (Organ_01)](exhaust-organ-interior.md) | LL | none |  | Verified | ✓ | makred as unsafe, ER has other problem with this connection: you can enter mist from the wrong side, fall, and enter sinner's road. It isn't itemless; depends on mist rooms if naked |
| L | left | left platform | [Sinner's Road Mist Maze Completed (Dust_Maze_08_completed)](../sinner-s-road/sinner-s-road-mist-maze-completed.md) | UR | none |  | Verified | ✓ |  |
| R | right | right platform | [Bilewater Organ Entrance (Shadow_04)](bilewater-organ-entrance.md) | L | prereq Bilewater Mist Entrance Wall IN Bilewater Organ Entrance |  | Verified | ✓ | impossible to destroy in this room |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LPM | left plat to middle | left platform | middle platform | faydown cloak OR drifter's cloak OR run right OR dash right OR clawline right OR sharpdart OR silk soar OR scuttlebrace OR swim |  | Verified | ✓ |  |
| LPM | left plat to middle | middle platform | left platform | faydown cloak OR drifter's cloak OR run left OR dash left OR clawline left OR sharpdart OR silk soar OR scuttlebrace OR swim |  | Verified | ✓ |  |
| RPM | right plat to middle | right platform | middle platform | swim OR   (proficient movement AND(  (clawline left x 2 AND sharpdart x 2 AND (ledge grab left OR cling grip left)) OR (clawline left x 3 AND (faydown OR (drifters AND (ledge grab left OR cling grip left))))   OR medium wanderer voltwater pogo x 6 OR hard wanderer voltwater pogo x 5 OR hard hunter voltwater pogo x 3)) |  | Verified | ✓ |  |
| RPM | right plat to middle | middle platform | right platform | swim OR   (proficient movement AND ( (clawline right x 2 AND sharpdart AND (ledge grab right OR cling grip right))  OR (clawline right x 3 AND (faydown OR (drifters AND (ledge grab right OR cling grip right))))  OR medium wanderer voltwater pogo x 6 OR hard wanderer voltwater pogo x 5 OR hard hunter voltwater pogo x 3)) |  | Verified | ✓ | slightly easier than entering from "bilewater/mist" |
| MPU | mid plat to upper | middle platform | upper door plat | silk soar |  | Verified | ✓ |  |
| MPU | mid plat to upper | upper door plat | middle platform | none |  | Verified | ✓ | falling |
| LPF | left plat to flea | left platform | flea hall plat | silk soar  OR (easy [hunter,wanderer] voltwater pogo AND faydown AND dash either AND (cling grip right OR medium scuttlebrace))  OR (medium [hunter,wanderer] voltwater pogo x 2 AND faydown AND clawline left AND (ledge grab right OR cling grip right OR hard scuttlebrace))  OR (hard wanderer voltwater pogo AND faydown AND (cling grip right OR CBT scuttlebrace)) |  | Verified | ✓ |  |
| LPF | left plat to flea | flea hall plat | left platform | none |  | Verified | ✓ | falling |
| UPF | upper plat to flea | upper door plat | flea hall plat | cling grip left OR scuttlebrace OR ((ledge grab left OR clawline left) AND faydown) |  | Verified | ✓ | added clawline + faydown |
| UPF | upper plat to flea | flea hall plat | upper door plat | drifter's cloak OR faydown cloak OR run OR dash right OR clawline right x 3 OR sharpdart x 3 OR scuttlebrace |  | Verified | ✓ |  |
| F1 | Fishing 1 | right platform | Fishing Spot 1 | None |  | Verified |  |  |
| F2 | Fishing 2 | middle platform | Fishing Spot 1 | None |  | Verified |  |  |
| F3 | Fishing 3 | left platform | Fishing Spot 1 | None |  | Verified |  |  |
| F4 | Fishing 4 | flea hall plat | Fishing Spot 2 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Exhaust Organ - Flea Is Tired Of Organ Music | flea hall plat | (swim OR cling grip left OR faydown cloak OR medium scuttlebrace OR (easy scuttlebrace AND dash left) OR (silk soar AND (clawline left OR ((drifter's cloak OR sharpdart) AND ledge grab left)))) AND break vines left |  | Verified | collectible | ✓ | Formerly: Flea Rescue |
| 2 | muckmaggot 1 | flea hall plat | Combat requirements |  | Verified | enemy |  |  |
| 3 | muckmaggot 2 | middle platform | Combat requirements |  | Verified | enemy |  |  |
| 4 | muckmaggot 3 | right platform | Combat requirements |  | Verified | enemy |  |  |
| 5 | muckmaggot 4 | left platform | Combat requirements |  | Verified | enemy |  |  |
| 6 | Fishing Spot 1 — Swamp Bilewater Low | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 7 | Fishing Spot 2 — Swamp Bilewater Low | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Room Images

### Connections

[![Connections for Exhaust Organ Exterior (Dust_09)](../00-annotations/bilewater/exhaust-organ-exterior-connections.png)](../00-annotations/bilewater/exhaust-organ-exterior-connections.png)

### Checks

[![Checks for Exhaust Organ Exterior (Dust_09)](../00-annotations/bilewater/exhaust-organ-exterior-checks.png)](../00-annotations/bilewater/exhaust-organ-exterior-checks.png)

### Scene

[![Scene for Exhaust Organ Exterior (Dust_09)](../00-annotations/bilewater/exhaust-organ-exterior-scene.png)](../00-annotations/bilewater/exhaust-organ-exterior-scene.png)

# Exhaust Organ Interior (Organ_01)

**Game ID:** Organ_01

**Contributors:** Hutyrix, Herchey's cool "KING" hat with spikes on it

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | elevator | ✓ |
| S2 | top layer | ✓ |
| S3 | ground floor | ✓ |
| S4 | junction | ✓ |
| S5 | bench room | ✓ |
| S6 | right column | ✓ |
| S7 | broken elevator | ✓ |
| S8 | upper door | ✓ |
| S9 | cocoon nursery | ✓ |
| S10 | upper junction | ✓ |
| S11 | quick stop | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UE | Underworks Elevator | elevator | [Underworks Exhaust Organ Transit (Library_12)](../underworks/underworks-exhaust-organ-transit.md) | EV | none |  | Verified | ✓ |  |
| ML | mid left | upper door | [Exhaust Organ Exterior (Dust_09)](exhaust-organ-exterior.md) | UD | none |  | Verified | ✓ | makred as unsafe, ER has other problem with this connection: you can enter mist from the wrong side, fall, and enter sinner's road. It isn't itemless; depends on mist rooms if naked  Additionally, in 0.6.0, it falsely requires needolin (mist logic), played ER the other day and it teleported me there  Remove all 4 unsafe markers when mist logic will be completed, and Dust_09 -> Dust_05 needolinless drop will be considered in logic -Hutyrix, Dec 13 2026 |
| LL | low left | ground floor | [Exhaust Organ Exterior (Dust_09)](exhaust-organ-exterior.md) | LD | none |  | Verified | ✓ | makred as unsafe, ER has other problem with this connection: you can enter mist from the wrong side, fall, and enter sinner's road. It isn't itemless; depends on mist rooms if naked |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TE | top to elevator | top layer | elevator | complete Boss: Phantom |  | Verified | ✓ | Silken |
| TE | top to elevator | elevator | top layer | complete Boss: Phantom |  | Verified | ✓ | Sister |
| GBE | ground to broken elevator | ground floor | broken elevator | silk soar OR   ((cling grip either OR (medium scuttlebrace AND (faydown OR easy flea brew stall OR (proficient movement AND ledge grab either))))  AND  ((faydown AND easy pogo off drapefly) OR prereq Exhaust Organ - Fix The Broken Elevator OR  (elite ball knowledge AND medium curveclaw use (Jump TWICE, after curveclaw use and before curveclaw hits elevator, because it would despawn for being too far from hornet. You will know when curveclaw hit.)))) |  | Verified | ✓ | Voided (faydown cloak AND easy enemy pogo off Drapefly AND attack up) syntax. Feels impossible with most crests, not easy. (just joking it's impossible 100% always) Added ebk curveclaw! |
| GBE | ground to broken elevator | broken elevator | ground floor | complete Exhaust Organ - Fix The Broken Elevator |  | Verified | ✓ |  |
| GRC | ground to right column | ground floor | right column | silk soar OR cling grip right OR ledge grab right OR faydown OR scuttlebrace OR easy pogo off drapefly OR easy [plasmium,delvers drill] stall OR easy shaman pogo OR easy beast charge OR easy beast heal stall OR medium flea brew stall |  | Verified | ✓ | With anything from this list, cling grip left is enough to reach everything in this room, if you're not naked |
| GRC | ground to right column | right column | ground floor | none |  | Verified | ✓ |  |
| MRC | maze to right column | junction | right column | (faydown cloak AND (cling grip either OR ledge grab right OR proficient movement)) OR easy [hunter, reaper, wanderer, architect, shaman] pogo OR medium witch pogo OR cbt beast pogo OR easy delvers drill stall OR (proficient movement AND cling grip right AND (run right OR dash right OR cling grip left OR cbt naked pogo)) |  | Verified | ✓ | Always possible w/ cloak |
| MRC | maze to right column | right column | junction | cling grip both OR (cling grip right AND (easy [reaper, wanderer, architect, shaman] pogo OR hard [hunter,witch] pogo (backpogos) OR (spike pogo AND faydown cloak) OR clawline right 3)) OR (cling grip left AND (medium hazard respawn (3rd checkpoint on the way) OR easy [hunter, reaper, wanderer, witch, architect, shaman] pogo OR medium beast pogo OR faydown OR clawline left)) OR ((cling grip either OR medium scuttlebrace) AND (medium [reaper,shaman] pogo OR medium delvers drill stall)) OR (hard scuttlebrace AND hard [hunter,wanderer, beast, witch, architect] pogo (all those crests are difficult in their own ways. If not the bench nearby, skip would be unbearable. Good Luck!)) |  | Verified | ✓ |  |
| GB | ground to bench room | ground floor | bench room | silk soar OR cling grip either OR scuttlebrace |  | Verified | ✓ |  |
| GB | ground to bench room | bench room | ground floor | none |  | Verified | ✓ |  |
| MBE | maze to broken elevator | junction | broken elevator | attack left OR attack down |  | Verified | ✓ | old logic: attack left. All pogos can destroy it |
| MBE | maze to broken elevator | broken elevator | junction | none |  | Verified | ✓ |  |
| NA | nursery access | junction | cocoon nursery | none |  | Verified | ✓ |  |
| NA | nursery access | cocoon nursery | junction | scuttlebrace OR silk soar OR cling grip either |  | Verified | ✓ |  |
| EU | elevator to upper | broken elevator | upper junction | silk soar OR cling grip left OR scuttlebrace OR (cling grip right AND faydown) |  | Verified | ✓ |  |
| EU | elevator to upper | upper junction | broken elevator | none |  | Verified | ✓ | Before breaking elevator, go through junction, still free |
| UDA | upper door access | upper junction | upper door | none |  | Verified | ✓ |  |
| UDA | upper door access | upper door | upper junction | scuttlebrace OR cling grip either |  | Verified | ✓ |  |
| UT | upper to stop | upper junction | quick stop | ledge grab right OR cling grip right OR dash right OR sharpdart OR clawline right OR scuttlebrace OR faydown OR drifter's OR easy beast pogo OR (easy [hunter, reaper, wanderer, witch, architect, shaman] pogo (spike pogo))  OR proficient movement |  | Verified | ✓ |  |
| UT | upper to stop | quick stop | upper junction | cling grip left OR scuttlebrace OR (faydown AND (proficient movement OR ledge grab left OR cling grip right)) OR (easy [hunter, reaper, wanderer, witch, architect, shaman] pogo OR medium beast pogo)  OR (spike pogo AND proficient movement) |  | Verified | ✓ | Added medium beast pogo (hug the wall and pogo INTO the wall to ricochet into spikes) -Hutyrix |
| STT | stop to top | quick stop | top layer | cling grip both OR  (faydown AND cling grip either) OR (easy [hunter, reaper, wanderer, architect, shaman] pogo OR medium [witch,beast] pogo (spike pogo))  OR (spike pogo AND proficient movement) |  | Verified | ✓ | Soar would also work without steam. Not included because already always possible when cloaked. |
| STT | stop to top | top layer | quick stop | none |  | Verified | ✓ |  |
| JT | junction transfer | junction | upper junction | cling grip left OR scuttlebrace OR (faydown AND cling grip right) |  | Verified | ✓ |  |
| JT | junction transfer | upper junction | junction | none |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Exhaust Organ - Silk Grub Listening To Mozart In the Cocoon | cocoon nursery | none |  | Verified | collectible | ✓ | Formerly: Silk Grub Large Cocoon |
| 2 | Exhaust Organ - Backstage Organ Bench | bench room | none |  | Verified | bench | ✓ | Formerly: Organ Bench |
| 3 | Exhaust Organ - Fix The Broken Elevator | broken elevator | none |  | Verified | blockade | ✓ |  |
| 4 | Boss: Phantom | top layer | ( dash either OR run ) AND Combat Requirements |  | Verified | boss | ✓ |  |
| 5 | Phantom 1 | top layer | (dash either OR run) AND Combat Requirements |  | Verified | enemy | ✓ | FSM Boolean flags: defeatedPhantom |
| 6 | Drapefly 1 | ground floor | none |  | Verified | enemy | ✓ |  |
| 7 | Drapefly 2 | ground floor | none |  | Verified | enemy | ✓ |  |
| 8 | Drapefly 3 | cocoon nursery | none |  | Verified | enemy | ✓ |  |

## Notes

New skips added from ground floor to Phantom: soar+beast, faydown and cling grip right, drapefly + cling grip left, and scuttle only! Hutyrix 12/08/26

## Room Images

### Connections

[![Connections for Exhaust Organ Interior (Organ_01)](../00-annotations/bilewater/exhaust-organ-interior-connections.png)](../00-annotations/bilewater/exhaust-organ-interior-connections.png)

### Checks

[![Checks for Exhaust Organ Interior (Organ_01)](../00-annotations/bilewater/exhaust-organ-interior-checks.png)](../00-annotations/bilewater/exhaust-organ-interior-checks.png)

### Scene

[![Scene for Exhaust Organ Interior (Organ_01)](../00-annotations/bilewater/exhaust-organ-interior-scene.png)](../00-annotations/bilewater/exhaust-organ-interior-scene.png)

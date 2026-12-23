# Brightvein (Peak_06)

**Game ID:** Peak_06

**Contributors:** Hutyrix, Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Left | ✓ |
| S2 | Mid | ✓ |
| S3 | Top | ✓ |
| S4 | Shard Left | ✓ |
| S5 | Shard Right | ✓ |
| S6 | Lowest Mnemonord | ✓ |
| S7 | Fishing Spot 1 | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | Left | [Brightvein Entrance (Peak_06b)](brightvein-entrance.md) | D | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S1 | LefttoleftShard | Left | Shard Left | easy voltvessels use OR (medium curveclaw use AND faydown) |  | Verified | ✓ | enhance volt with water faydown required because projectile would despawn |
| S2 | MidtoLeftShard | Mid | Shard Left | attack up OR (faydown AND attack either) |  | Verified |  |  |
| S3 | LefttorightShard | Left | Shard Right | easy voltvessels use |  | Verified | ✓ | enhance volt with water |
| S4 | MidtoRightShard | Mid | Shard Right | attack up OR (faydown AND attack either) |  | Verified |  |  |
| M1 | LefttoMnemonord | Left | Lowest Mnemonord | medium voltvessels use x 3 AND  (faydown OR run right OR (swim AND easy damage boost x 3)) |  | Verified | ✓ |  |
| M2 | MidtoMnemonord | Mid | Lowest Mnemonord | faydown OR clawline right x 1 OR [beast,architect] attack down OR (shaman attack down AND easy damage boost off Mnemonord x 1) |  | Verified | ✓ |  |
| LM | LefttoMid | Left | Mid | silk soar x 1 OR (intended pogo off Mnemonid AND faydown AND (cling grip left OR easy scuttlebrace)) OR (intended pogo off Mnemonid AND clawline both x 2 AND run right AND (cling grip left OR easy scuttlebrace))  OR (faydown AND easy drill crystal pogo AND easy damage boost off Mnemonid x 1 AND (cling grip left OR easy scuttlebrace OR (CBT damage boost off Mnemonid x 3 AND CBT drill crystal pogo AND CBT delvers drill use x 11 (Absolute thaw... i mean shaw!))))  OR (faydown AND medium shaman pogo AND intended pogo off Mnemonid AND (cling grip right OR medium scuttlebrace OR clawline right OR proficient movement)) OR (faydown AND intended pogo off Mnemonid AND cling grip right AND (medium beast pogo OR hard [reaper,wanderer] pogo (you have to pogo 2nd Mnemonid twice in quick succesion)))  OR (medium beast pogo AND medium damage boost off Mnemonid AND clawline left AND (cling grip left OR easy scuttlebrace))  OR (run right AND medium shaman pogo AND intended pogo off Mnemonid AND clawline left AND (cling grip left OR easy scuttlebrace)) |  | Verified | ✓ | Not writing voltwater pogos, because you can already destroy both mnemonords and shell shard caches with voltvessels, with 6 crests instead of two. And mask shard requires soar regardless |
| MT | MidtoTop | Mid | Top | (faydown AND intended pogo off Mnemonord AND clawline both AND (cling grip right OR medium scuttlebrace))  OR (faydown AND medium shaman pogo AND intended pogo off Mnemonord) OR (faydown AND medium beast pogo AND intended pogo off Mnemonord AND (ledge grab right OR cling grip right OR medium scuttlebrace OR ((clawline right OR sharpdart) AND cling grip left))) OR (faydown AND medium reaper pogo AND intended pogo off Mnemonord AND medium damage boost off Mnemonord x 1 AND (ledge grab right OR cling grip right OR medium scuttlebrace OR (cling grip left AND (clawline right OR sharpdart OR proficient movement)))) OR (faydown AND hard damage boost off Mnemonord x 2 AND hard architect pogo AND intended pogo off Mnemonord AND (ledge grab right OR cling grip right OR medium scuttlebrace OR ((clawline right OR sharpdart) AND cling grip left)))  OR (faydown AND hard damage boost off Mnemonord x 3 AND intended pogo off Mnemonord AND (cling grip left OR dash left OR sharpdart) AND (cling grip right OR hard scuttlebrace))  OR (hard silk soar cancel x 2 AND hard damage boost x 4 AND faydown AND (cling grip right OR medium shaman pogo OR (ledge grab right AND (hard [hunter,reaper,wanderer,witch] pogo OR hard beast heal stall))))  OR (elite ball knowledge AND CBT silk soar cancel x 2 AND CBT damage boost x 1 AND faydown AND (medium [reaper,architect,shaman] pogo OR hard [hunter,wanderer,beast,witch] pogo (EBK because you have to know mnemonords have 50HP, leave {mnemonord 6 in debug mode OR mnemonord 4 listed here} at 5HP or less {making him onetapped by silk soar}, and only then you should use soar below again to pierce him without stopping soar. Also involves backpogos, weird wanderer brightice pogos, and other stupid tricks. Good luck.))) |  | Verified | ✓ | clawline both is only no-skip syntax, mainly because it's hard to do it hitless/without damage tanks  no silk eco needed, renewable from mnemonords  damage boosts are not exact, but approximate  below this messaege is small part of logic WITHOUT mnemonords, relevant only with souls rando, but CBT & EBK when you get soul of those icy boys (aka almost can miss)  OR (medium silk soar cancel x 2 AND faydown AND (medium [reaper,architect,shaman] pogo OR hard [hunter,wanderer,beast,witch] pogo)) |
| LM | LefttoMid | Mid | Left | none (falling) |  | Verified | ✓ |  |
| MT | MidtoTop | Top | Mid | proficient movement OR drifters (long fall) |  | Verified | ✓ |  |
| FSH | Fishing | Left | Fishing Spot 1 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Mount Fay - Shell Shard Cache #3 | Shard Right | none |  | Verified | resource | ✓ | old logic: silk Soar OR ( clawline Both AND cling grip Either ) |
| 2 | Mount Fay - Shell Shard Cache #4 | Shard Left | none |  | Verified | resource | ✓ | old logic: silk Soar OR ( clawline Both AND cling grip Either ) |
| 3 | Brightvein - Maskshard | Top | Silk soar x 1 |  | Verified | collectible | ✓ |  |
| 4 | Mnemonid 1 | Left | faydown OR silk soar x 1 OR shaman attack up |  | Verified | enemy | ✓ |  |
| 5 | Mnemonid 2 | Left | faydown OR (run right AND clawline right) |  | Verified | enemy | ✓ |  |
| 6 | Mnemonord 5 | Lowest Mnemonord | none |  | Verified | enemy | ✓ | old logic fro mid: Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |
| 7 | Mnemonord 1 | Mid | Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |  | Verified | enemy |  |  |
| 8 | Mnemonord 2 | Mid | Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |  | Verified | enemy |  |  |
| 9 | Mnemonord 3 | Mid | Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |  | Verified | enemy |  |  |
| 10 | Mnemonord 4 | Mid | Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |  | Verified | enemy | ✓ | Problematic mnemonord for silk soar, that's why CBT is CBT |
| 11 | Mnemonord 6 | Mid | Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |  | Verified | enemy |  |  |
| 12 | Mnemonord 7 | Mid | Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |  | Verified | enemy |  |  |
| 13 | Mnemonord 8 | Mid | Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |  | Verified | enemy |  |  |
| 14 | Mnemonord 9 | Mid | Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |  | Verified | enemy |  |  |
| 15 | Mnemonord 10 | Mid | Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |  | Verified | enemy | ✓ |  |
| 16 | Mnemonord 11 | Mid | Clawline Both AND Cling Grip Both AND Faydown Cloak AND intended pogo off Mnemonord |  | Verified | enemy |  |  |
| 17 | Fishing Spot 1 — Peak Core | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

MASSIVE overhaul, by Hutyrix 11/29/26
I want to update it even more in December - subrooms from mid to top
And maybe, just maybe... mask shard without faydown.

## Room Images

### Connections

[![Connections for Brightvein (Peak_06)](../00-annotations/mount-fay/brightvein-connections.png)](../00-annotations/mount-fay/brightvein-connections.png)

### Checks

[![Checks for Brightvein (Peak_06)](../00-annotations/mount-fay/brightvein-checks.png)](../00-annotations/mount-fay/brightvein-checks.png)

### Scene

[![Scene for Brightvein (Peak_06)](../00-annotations/mount-fay/brightvein-scene.png)](../00-annotations/mount-fay/brightvein-scene.png)

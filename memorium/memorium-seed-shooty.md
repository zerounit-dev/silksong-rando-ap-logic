# Memorium Seed Shooty (Arborium_03)

**Game ID:** Arborium_03

**Contributors:** heric, hutyrix, Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Middle | ✓ |
| S2 | Bottom | ✓ |
| S3 | Top | ✓ |
| S4 | Not connected | ✓ |
| S5 | Flower hell | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UT | left1 | Not connected | [Memorium Karak (Arborium_06)](memorium-karak.md) | R | nada |  | Verified | ✓ |  |
| LL | left3 | Middle | [Memorium Rhino Room (Arborium_02)](memorium-rhino-room.md) | R | nada |  | Verified | ✓ |  |
| BL | left4 | Bottom | [Memorium Bench (Arborium_04)](memorium-bench.md) | R | nada |  | Verified | ✓ |  |
| T | left2 | Top | [Memorium Water Room (Arborium_05)](memorium-water-room.md) | R | nada |  | Verified | ✓ |  |
| R | right1 | Middle | [Memorium Puzzle (Arborium_10)](memorium-puzzle.md) | L | nada |  | Verified | ✓ |  |
| LR | right2 | Bottom | [Shopkeeper Hides (Arborium_11)](shopkeeper-hides.md) | L | nada |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | down | Top | Middle | nada |  | Verified | ✓ |  |
| 2 | down2 | Middle | Bottom | nada |  | Verified | ✓ |  |
| 3 | up1 | Middle | Top | (faydown AND (cling grip either OR (Easy scuttlebrace)))  OR silk soar OR (faydown AND easy pogo off pollenica AND (easy [reaper,wanderer,shaman] pogo OR medium [hunter] pogo)) OR (ledge grab either AND faydown AND easy pogo off pollenica AND (easy [hunter,beast,witch,architect] pogo)) OR (cling grip right AND (hard reaper bind stall OR hard shaman pogo OR (hard reaper pogo AND medium damage boost) OR ((cbt wanderer  bind stall OR (hard wanderer bind stall AND clawline right x 1)) AND hard multibinder stall))) OR (cling grip either AND drifters AND easy shaman pogo) OR (cling grip left AND hard flea brew stall AND hard beast heal stall) OR (drifters AND medium drill crystal pogo AND medium damage boost off pollenica) OR (cling grip either AND hard drill crystal pogo AND hard damage boost off pollenica 3) OR (CBT drill crystal pogo AND CBT damage boost off pollenica 3 (~30% success rate if you know what you're doing)) |  | Verified | ✓ | couldn't replicate  reaper + cling grip right, removed, probably it was old syntax without mentioning heal stall?   (heric here I KNOW its possible but I cant recreat it for the life of me so wont add it back) |
| 4 | up2 | Bottom | Middle | silk soar OR cling grip left OR (Faydown AND (cling grip right OR medium shaman pogo OR ledge grab right OR medium beast needle strike OR (easy damage boost off mawling AND (easy beast pogo OR dash right OR clawline right OR drifters)))) OR easy scuttlebrace(hutyrix added this from report in discord 16/11, not to mention cling grip both was NOT accounted) |  | Verified | ✓ |  |
| 5 | up3 | Bottom | Top | silk soar x 1 AND proficient movement |  | Verified | ✓ |  |
| FH | Flower hell | Flower hell | Top | cling grip left OR faydown cloak OR silk soar OR scuttlebrace |  | Verified | ✓ | some one can see if theres more here if they please |
| FH | Flower hell | Top | Flower hell | None |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Memorium - Orders | Not connected | nada |  | Verified | lore | ✓ | just name required |
| 2 | Phacia 1 | Flower hell | None |  | Verified | enemy | ✓ | Another subroom required  for entrance + soul randomizers going from top transition  Probably attack up is enough lol |
| 3 | Phacia 2 | Flower hell | None |  | Verified | enemy | ✓ | Another subroom required for entrance + soul randomizers going from top transition  But it will definitely need another subroom when attack randomizer will release (movement instead of upslash) |
| 4 | Memoria 1 | Not connected | Invalid |  | Verified | enemy | ✓ | I think this enemy doesn't exist? ~Hutyrix |
| 5 | Pollenica 1 | Flower hell | None |  | Verified | enemy | ✓ |  |
| 6 | Pollenica 2 | Top | silk soar x 1 OR Easy scuttlebrace OR cling grip left |  | Verified | enemy | ✓ |  |
| 7 | Pollenica 3 | Middle | attack up |  | Verified | enemy | ✓ |  |
| 8 | Pollenica 4 | Top | invalid |  | Verified | enemy | ✓ | I think this enemy doesn't exist? Checked ~Hutyrix |
| 9 | Mawling 1 | Middle | None |  | Verified | enemy | ✓ |  |
| 10 | Mawling 2 | Middle | none |  | Verified | enemy | ✓ |  |

## Room Images

### Connections

[![Connections for Memorium Seed Shooty (Arborium_03)](../00-annotations/memorium/memorium-seed-shooty-connections.png)](../00-annotations/memorium/memorium-seed-shooty-connections.png)

### Checks

[![Checks for Memorium Seed Shooty (Arborium_03)](../00-annotations/memorium/memorium-seed-shooty-checks.png)](../00-annotations/memorium/memorium-seed-shooty-checks.png)

### Scene

[![Scene for Memorium Seed Shooty (Arborium_03)](../00-annotations/memorium/memorium-seed-shooty-scene.png)](../00-annotations/memorium/memorium-seed-shooty-scene.png)

# Sinner's Road Hanging Cages (Dust_04)

**Game ID:** Dust_04

**Contributors:** herchey, hutyrix and Moriko Kyoho's dog

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | lower entry | ✓ |
| S2 | lower platform | ✓ |
| S3 | right ledge | ✓ |
| S4 | shard ledge | ✓ |
| S5 | upper entry | ✓ |
| S6 | shack | ✓ |
| S7 | top | ✓ |
| S8 | mid | ✓ |
| S9 | kitchen entrance | ✓ |
| S10 | ingredients for steel spines | ✓ |
| S11 | behind door | ✓ |
| S12 | Fishing Spot 1 | ✓ |
| S13 | Fishing Spot 2 | ✓ |

- **top:** Formerly: plat above upper door
- **mid:** Formerly: middle left plat 
- **kitchen entrance:** Formerly: right ledge

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LL | lower left | lower entry | [Sinner's Road Vertical Hall West (Dust_02)](sinner-s-road-vertical-hall-west.md) | MR | none |  | Verified | ✓ |  |
| R | right | kitchen entrance | [Sinner's Road Chef's Kitchen (Dust_Chef)](sinner-s-road-chef-s-kitchen.md) | L | none |  | Verified | ✓ | Now handled by DRC connection. |
| UL | upper left | upper entry | [Sinner's Road Vertical Hall West (Dust_02)](sinner-s-road-vertical-hall-west.md) | UR | none |  | Verified | ✓ |  |
| S | shack | shack | [Sinner's Road Shack (dust_shack)](sinner-s-road-shack.md) | L | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LP | lower entry to lower platform | lower entry | lower platform | easy pogo off [Roachcatcher,Roachfeeder] OR ledge grab right OR cling grip either OR clawline right OR sharpdart OR run right OR drifters OR faydown OR silk soar OR easy beast pogo OR medium [hunter,reaper,architect,shaman] pogo OR medium naked pogo OR easy wanderer charge OR medium [air bind, thread storm, parry, rune rage, pale nails, plasmium, voltvessels, flintslate, flea brew] stall |  | Verified | ✓ | Almost free |
| LP | lower entry to lower platform | lower platform | lower entry | none |  | Verified | ✓ |  |
| PK | lower platform to kitchen entrance | lower platform | kitchen entrance | none (even naked can pogo those) |  | Verified | ✓ | Free - Can be done with just bouncing on the spikes as-is. Keeping notes because I'm weird and paranoid. |
| PK | lower platform to kitchen entrance | kitchen entrance | lower platform | none (even naked can pogo those) |  | Verified | ✓ | Same as above.  Formerly: clawline left OR sharpdart OR swim OR enemy pogo OR drifter's cloak OR dash left  Formerly II:  spike pogo OR swim OR (dash left AND run left) |
| KFC | kitchen funny climb | kitchen entrance | right ledge | cling grip left OR silk soar x 1 OR easy scuttlebrace OR (faydown cloak AND (proficient movement OR ledge grab either OR cling grip right))   OR medium pogo off [ Roachcatcher,Roachfeeder] OR (hard pogo off mite AND (cloaked OR (dash left AND hard damage boost))) OR (easy [hunter, wanderer] voltwater pogo AND clawline right)  OR (elite ball knowledge AND (ledge grab right OR easy shaman pogo OR easy pogo off mite) AND (clawline left OR (sharpdart AND medium [reaper,beast,shaman] pogo))) |  | Verified | ✓ | There's options.  This part of syntax decides in practice if you can go from LL to UL |
| KFC | kitchen funny climb | right ledge | kitchen entrance | none (falling) |  | Verified | ✓ |  |
| MTR | mid to right | right ledge | mid | proficient movement OR   clawline left OR dash left OR drifters OR faydown OR sharpdart OR ledge grab left OR cling grip left   OR easy [hunter,reaper,beast,architect,shaman] pogo OR medium [wanderer,witch] pogo OR medium naked pogo |  | Verified | ✓ | Refined - 11/24 Hutyrix Always possible.  completly removed enemy pogo syntax, because it is irrelevant (always possible without them)  Reverse syntax is also irrelevant, itemless route: LPM -> PK |
| MTR | mid to right | mid | right ledge | none |  | Verified | ✓ |  |
| LMU | middle left plat to upper | mid | top | silk soar OR (cling grip left AND spike pogo) OR faydown cloak OR easy [reaper,wanderer,beast,witch,architect,shaman] pogo OR easy naked pogo OR (easy hunter pogo AND easy damage boost x 1) OR easy pogo off [Mite,Roachcatcher,Roachfeeder] |  | Verified | ✓ | Always possible.  Again, every crest works for something except hunter (the last time this happened was in Peak_01)  even naked is better, beacuse it CAN for some reason pogo those spike balls, lol  refined - 11/24 Hutyrix |
| LMU | middle left plat to upper | top | mid | none |  | Verified | ✓ |  |
| UP | upper entry to upper plat | top | upper entry | none |  | Verified | ✓ |  |
| UP | upper entry to upper plat | upper entry | top | ledge grab right OR cling grip either OR silk soar OR faydown cloak |  | Verified | ✓ |  |
| UES | upper entry to shack | top | shack | Clawline right 3 OR easy shaman scuttle slide OR ((Cling grip left OR faydown OR medium pogo off [ Roachcatcher,Roachfeeder] OR (cbt reaper pogo AND cbt damage boost)) AND (drifter’s cloak OR sharpdart 2 OR clawline right 2 OR (medium [voltvessels,flea brew,plasmium] stall 3 AND medium [hunter,architect] pogo (use instantly after pogo)))) |  | Verified | ✓ |  |
| UES | upper entry to shack | shack | top | (run AND (drifter's cloak OR clawline left OR sharpdart OR easy shaman pogo)) OR (dash left AND faydown cloak) OR clawline left 2 OR sharpdart 2  OR (hard hunter pogo AND hard voltvessels stall 2 (saves 1 HP!)) |  | Verified | ✓ | Old logic. Not updated because chance of making use of it is lowe than , because of already almost free MTR and LMU connections. |
| RSL | right ledge to shard ledge | right ledge | shard ledge | Faydown cloak OR silk soar OR ((run right OR clawline right OR sharpdart) AND (ledge grab right OR cling grip right)) OR hard shaman pogo OR easy shaman scuttle slide OR (medium reaper pogo AND medium flea brew stall 2 AND ledge grab right) |  | Verified | ✓ | movement logic tree, for rest of syntax ctrlF TSS |
| RSL | right ledge to shard ledge | shard ledge | right ledge | none |  | Verified | ✓ |  |
| SLS | shard ledge to shack | shard ledge | shack | silk soar OR (faydown AND medium pogo off [Roachcatcher, Roachfeeder]) |  | Verified | ✓ | more enemy pogo logic is accounted by UES |
| SLS | shard ledge to shack | shack | shard ledge | dash right OR clawline right OR drifters OR sharpdart OR easy [flea brew,plasmium] stall 2 OR easy flintslate stall 3 OR easy [hunter,beast, architect] pogo OR easy naked pogo |  | Verified | ✓ | movement tree, for rest of syntax look ctrlF FSS |
| LPM | lower plat to mid left plat | lower platform | mid | silk soar |  | Verified | ✓ |  |
| LPM | lower plat to mid left plat | mid | lower platform | none |  | Verified | ✓ |  |
| TSS | tool snipe spines | right ledge | ingredients for steel spines | easy [thread storm, threefold pin, voltvessels, curveclaw] use OR medium sting shard use 4 |  | Verified |  | breakables subroom |
| BSS | break steel spines | shard ledge | ingredients for steel spines | attack either |  | Verified |  | breakables subroom |
| CSS | crazy steel spines | top | ingredients for steel spines | elite ball knowledge AND (hard underworks silkshot use OR cbt deep docks silkshot use) |  | Verified |  | breakables subroom |
| FSS | falling snipe spines | shack | ingredients for steel spines | easy underworks silkshot use OR easy pale nails use 2 OR medium [silkspear,straight pin,longpin,throwing ring,conchcutter] use |  | Verified |  | ER breakables subroom |
| DRL | Drop to Right Ledge | shack | right ledge | none (falling) |  | Verified | ✓ | important for ER |
| DRC | DooR Connector | kitchen entrance | behind door | prereq Unlock the Kitchen Deadbolt IN Sinner's Road Chef's Kitchen |  | Verified | ✓ | important for ER |
| DRC | DooR Connector | behind door | kitchen entrance | prereq Unlock the Kitchen Deadbolt IN Sinner's Road Chef's Kitchen |  | Verified | ✓ | important for ER |
| F1 | Fishin 1 | lower entry | Fishing Spot 2 | None |  | Verified |  |  |
| F2 | Fishing 2 | lower platform | Fishing Spot 2 | None |  | Verified |  |  |
| F3 | Fishing 3 | kitchen entrance | Fishing Spot 1 | None |  | Verified |  |  |
| F4 | Fishing 4 | lower platform | Fishing Spot 1 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | My Missing Brother Wish Granted | top | complete THE My Missing Brother Wish Promised |  | Verified | event | ✓ |  |
| 2 | Sinner's Road - Shell Shards Lugoli Probably Threw Out: The First | ingredients for steel spines | none |  | Verified | collectible | ✓ | Formerly: Shell Shard Cache: Sinner’s Road #4 |
| 3 | Sinner's Road - Shell Shards Lugoli Probably Threw Out: The Second | ingredients for steel spines | none |  | Verified | collectible | ✓ | Formerly: Shell Shard Cache: Sinner’s Road #5 |
| 4 | Upper Entry Switch | upper entry | hit switch left OR hit switch up |  | Verified | switch | ✓ |  |
| 5 | Roachfeeder 1 | top | prereq THE my missing brother wish promised |  | Verified | enemy | ✓ | Spawn conditions: Save Courier Tall accepted=true, Save Courier Tall completed=false |
| 6 | Roachcatcher 1 | top | prereq THE my missing brother wish promised |  | Verified | enemy | ✓ | Spawn conditions: Save Courier Tall accepted=true, Save Courier Tall completed=false |
| 7 | Picnic Partner, the Roachcatcher | top | none |  | Verified | enemy | ✓ | Formerly: Roachcatcher 2 |
| 8 | Maximillian, the Roachfeeder | mid | none |  | Verified | enemy | ✓ | Formerly: Roachfeeder 2 |
| 9 | Roachcatcher 3 | lower platform | none |  | Verified | enemy | ✓ | Formerly: Roachcatcher 3 |
| 10 | Roachcatcher 4 | lower platform | invalid |  | Verified | enemy | ✓ | set to ambush hornet in fsm. unused or untriggered perhaps? - hero, 10/29 |
| 11 | Roachcatcher 5 | lower platform | invalid |  | Verified | enemy | ✓ | set to ambush hornet in fsm. unused or untriggered perhaps? - hero, 10/29 |
| 12 | Roachfeeder 3 | lower platform | none |  | Verified | enemy | ✓ | Formerly: Roachfeeder 3 |
| 13 | Dog, the Mite | kitchen entrance | none |  | Verified | enemy | ✓ | Formerly: Mite 1 |
| 14 | Tiny Man, the Mite | mid | none |  | Verified | enemy | ✓ | Formerly: Mite 2 |
| 15 | muckmaggot 1 | lower entry | Combat requirements |  | Verified | enemy |  |  |
| 16 | muckmaggot 2 | lower platform | Combat requirements |  | Verified | enemy |  |  |
| 17 | muckmaggot 3 | kitchen entrance | Combat requirements |  | Verified | enemy |  |  |
| 18 | Fishing Spot 1 — Swamp Sinners Mid | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 19 | Fishing Spot 2 — Swamp Sinners Mid | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

LL to UL will be in logic MUCH more often. RML and LMU reworked, other transitions not so much, Hutyrix 11/24/26
MASSIVE overhaul, everything will be thrice as likely to be in logic with skips enabled, Hutyrix 12/10/26

## Room Images

### Connections

[![Connections for Sinner's Road Hanging Cages (Dust_04)](../00-annotations/sinner-s-road/sinner-s-road-hanging-cages-connections.png)](../00-annotations/sinner-s-road/sinner-s-road-hanging-cages-connections.png)

### Checks

[![Checks for Sinner's Road Hanging Cages (Dust_04)](../00-annotations/sinner-s-road/sinner-s-road-hanging-cages-checks.png)](../00-annotations/sinner-s-road/sinner-s-road-hanging-cages-checks.png)

### Scene

[![Scene for Sinner's Road Hanging Cages (Dust_04)](../00-annotations/sinner-s-road/sinner-s-road-hanging-cages-scene.png)](../00-annotations/sinner-s-road/sinner-s-road-hanging-cages-scene.png)

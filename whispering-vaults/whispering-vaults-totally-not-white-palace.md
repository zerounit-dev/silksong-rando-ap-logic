# Whispering Vaults Totally Not White Palace (Library_07)

**Game ID:** Library_07

**Contributors:** Rebel, Gallos

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Up And Away | ✓ |
| S2 | Collectibles(TM) | ✓ |
| S3 | Collectibles 2(TM) | ✓ |
| S4 | Down We Go | ✓ |
| S5 | Sky High | ✓ |
| S6 | White Palace Top 1 | ✓ |
| S7 | White Palace Top 2 | ✓ |
| S8 | White Palace Right | ✓ |
| S9 | White Palace Left | ✓ |
| S10 | White Palace Center | ✓ |
| S11 | White Palace Bottom | ✓ |
| S12 | Center we stay | ✓ |
| S13 | why | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TL | left1 | Down We Go | [Whispering Vaults Bench (Library_08)](whispering-vaults-bench.md) | R | Nothing |  | Verified | ✓ |  |
| BL | left2 | Up And Away | [Whispering Vaults Below Bench (Library_06)](whispering-vaults-below-bench.md) | R | Nothing |  | Verified | ✓ |  |
| T | top1 | why | [Whispering Vaults Jumps (Library_09)](whispering-vaults-jumps.md) | B | Nothing |  | Verified | ✓ |  |
| B1 | bot1 | White Palace Bottom | [Bilewater Citadel Exit (Shadow_22)](../bilewater/bilewater-citadel-exit.md) | T1 | Nothing |  | Verified | ✓ |  |
| B2 | bot2 | White Palace Bottom | [Bilewater Citadel Exit (Shadow_22)](../bilewater/bilewater-citadel-exit.md) | T2 | nothing |  | Verified | ✓ |  |
| B3 | bot3 | White Palace Bottom | [Bilewater Citadel Exit (Shadow_22)](../bilewater/bilewater-citadel-exit.md) | T3 | nothing |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ET | Entrance Travel | Up And Away | Center we stay | Silk Soar  OR cling grip right OR (cling grip left AND faydown) |  | Verified | ✓ |  |
| ET | Entrance Travel | Center we stay | Up And Away | Nothing (Fall) |  | Verified | ✓ |  |
| CD | stay to we go | Center we stay | Down We Go | Silk Soar  OR cling grip right OR (cling grip left AND faydown) |  | Verified | ✓ |  |
| CD | stay to we go | Down We Go | Center we stay | none |  | Verified | ✓ |  |
| MC | More Collecting | Collectibles(TM) | Center we stay | none |  | Verified | ✓ |  |
| MC | More Collecting | Center we stay | Collectibles(TM) | Nothing |  | Verified | ✓ |  |
| NHA | NOT HIM AGAIN! | Collectibles(TM) | White Palace Top 1 | Activate Whispering Vaults: Clawline Ring |  | Verified | ✓ |  |
| NHA | NOT HIM AGAIN! | White Palace Top 1 | Collectibles(TM) | Activate Whispering Vaults: Clawline Ring AND ((easy shaman pogo AND (easy scuttlebrace OR cling grip either)) OR (faydown AND spike pogo AND (cling grip either OR ledge grab either OR easy scuttlebrace))) |  | Verified | ✓ |  |
| 1T2 | top 1 to top 2 | White Palace Top 1 | White Palace Top 2 | spike pogo OR dash right OR clawline right x 2 OR faydown OR drifters |  | Verified | ✓ |  |
| 1T2 | top 1 to top 2 | White Palace Top 2 | White Palace Top 1 | (spike pogo OR dash left OR clawline left x 2 OR faydown OR drifters) AND (cling grip left OR easy shaman pogo) |  | Verified | ✓ |  |
| WTR | top to right | White Palace Top 2 | White Palace Right | spike pogo OR drifters |  | Verified | ✓ |  |
| WRB | right to bottom | White Palace Right | White Palace Bottom | none |  | Verified | ✓ |  |
| WRC | right to center | White Palace Right | White Palace Center | ((clawline left OR sharpdart) AND (faydown OR drifters OR cling grip either OR proficient movement) AND spike pogo) OR ((faydown OR drifters OR (dash left AND proficient movement)) AND cling grip left AND spike pogo) OR hard shaman scuttle slide |  | Verified | ✓ |  |
| WRC | right to center | White Palace Center | White Palace Right | spike pogo |  | Verified | ✓ |  |
| WCL | center to left | White Palace Center | White Palace Left | spike pogo AND (cling grip left OR faydown OR easy shaman pogo) |  | Verified | ✓ |  |
| WLS | left to stay | White Palace Left | Sky High | Activate Whispering Vaults - Palace open switch AND (cling grip either OR easy scuttlebrace OR (activate Whispering Vaults - Air current switch AND drifters)) |  | Verified | ✓ |  |
| WLS | left to stay | Sky High | White Palace Left | Activate Whispering Vaults - Palace open switch |  | Verified | ✓ |  |
| SC2 | stay to collectible 2 | Sky High | Collectibles 2(TM) | Activate Whispering Vaults - Palace open switch AND (cling grip either OR easy scuttlebrace OR (activate Whispering Vaults - Air current switch AND drifters)) |  | Verified | ✓ |  |
| SC2 | stay to collectible 2 | Collectibles 2(TM) | Sky High | Activate Whispering Vaults - Palace open switch |  | Verified | ✓ |  |
| why | hard needs cling | Sky High | why | (cling grip either OR easy scuttlebrace OR (medium silk soar cancel AND faydown)) |  | Verified | ✓ |  |
| why | hard needs cling | why | Sky High | none |  | Verified | ✓ |  |
| SS | sky to stay | Sky High | Center we stay | Activate Whispering Vaults - Palace open switch AND (cling grip either OR easy scuttlebrace OR (activate Whispering Vaults - Air current switch AND drifters)) |  | Verified | ✓ |  |
| SS | sky to stay | Center we stay | Sky High | Activate Whispering Vaults - Palace open switch |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Whispering Vaults: Clawline Ring | Collectibles(TM) | Clawline either |  | Verified | switch | ✓ |  |
| 2 | AP Minor Cache - Whispering Vaults - Rosary Cache #5 | Collectibles 2(TM) | Nothing. |  | Verified | resource | ✓ |  |
| 3 | AP Minor Cache - Whispering Vaults - Shell Shard Cache #1 | Collectibles(TM) | clear Whispering Vaults - Palace wall 1 AND clear Whispering Vaults - Palace wall 2 |  | Verified | resource | ✓ |  |
| 4 | Whispering Vaults - Palace wall 1 | Collectibles(TM) | Break Wall Right |  | Verified | blockade | ✓ |  |
| 5 | Whispering Vaults - Palace wall 2 | Collectibles(TM) | Break Wall Right |  | Verified | blockade | ✓ |  |
| 6 | Whispering Vaults - Air current switch | White Palace Left | attack either AND (drifters OR (proficient movement AND spike pogo) OR (faydown AND cling grip both)) |  | Verified | switch | ✓ |  |
| 7 | Whispering Vaults - Palace open switch | White Palace Left | drifters OR (proficient movement AND spike pogo) OR (faydown AND cling grip both) |  | Verified | switch | ✓ |  |

## Room Images

### Connections

[![Connections for Whispering Vaults Totally Not White Palace (Library_07)](../00-annotations/whispering-vaults/whispering-vaults-totally-not-white-palace-connections.png)](../00-annotations/whispering-vaults/whispering-vaults-totally-not-white-palace-connections.png)

### Checks

[![Checks for Whispering Vaults Totally Not White Palace (Library_07)](../00-annotations/whispering-vaults/whispering-vaults-totally-not-white-palace-checks.png)](../00-annotations/whispering-vaults/whispering-vaults-totally-not-white-palace-checks.png)

### Scene

[![Scene for Whispering Vaults Totally Not White Palace (Library_07)](../00-annotations/whispering-vaults/whispering-vaults-totally-not-white-palace-scene.png)](../00-annotations/whispering-vaults/whispering-vaults-totally-not-white-palace-scene.png)

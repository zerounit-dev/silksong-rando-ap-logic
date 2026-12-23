# Sinner's Road Chef's Kitchen (Dust_Chef)

**Game ID:** Dust_Chef

**Contributors:** herchey, hutyrix and some pop-tarts

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | mid | ✓ |
| S2 | upper | ✓ |
| S3 | basement | ✓ |
| S4 | door | ✓ |
| S5 | lever | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left | door | [Sinner's Road Hanging Cages (Dust_04)](sinner-s-road-hanging-cages.md) | R | none |  | Verified | ✓ |  |
| H | hatch | basement | [Sinner's Road Muckroach Cages (Dust_03)](sinner-s-road-muckroach-cages.md) | C | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LU | lower to upper | mid | upper | faydown cloak OR silk soar x 1 |  | Verified | ✓ | Could be better. don't want to include cling grip right for now -Hutyrix 11/26/26  rip OR (cbt shaman pogo AND cbt pale nails stall x 3 AND ledge grab right) |
| LU | lower to upper | upper | mid | none |  | Verified | ✓ |  |
| BL | basement to lower | basement | mid | scuttlebrace OR cling grip either OR silk soar x 2 OR (faydown AND ledge grab left) |  | Verified | ✓ | rip OR (medium pale nails stall x 1 AND medium shaman pogo AND faydown) |
| BL | basement to lower | mid | basement | invalid (true one-way) |  | Verified | ✓ |  |
| DM | door to mid | door | mid | prereq Unlock the Kitchen Deadbolt |  | Verified |  |  |
| DM | door to mid | mid | door | prereq Unlock the Kitchen Deadbolt |  | Verified |  |  |
| MLV | mid lever switch | mid | lever | hit switch either |  | Verified |  |  |
| DLV | door lever switch | door | lever | elite ball knowledge AND ([reaper,witch,architect,shaman] attack right OR easy [hunter,wanderer, beast] charge OR (easy beast heal stall AND beast longclaw right)) |  | Verified |  | shouldn't be considered outside entrance randomizer, because Dust_04 prereq unlock stays the same -Hutyrix 11/26/26 |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Unlock the Kitchen Deadbolt | lever | none |  | Verified | switch | ✓ | Formerly: Sinner's Road Chef's Kitchen Door Switch |
| 2 | Boss: Disgraced Chef Lugoli | upper | Combat Requirements |  | Verified | boss | ✓ | Jim |
| 3 | Disgraced Chef Lugoli 1 | upper | none |  | Verified | enemy | ✓ | Jim  Spawn conditions: defeatedRoachkeeperChef=false |
| 4 | Makenna, the Roachserver | upper | none |  | Verified | enemy | ✓ | Formerly: Roachserver 1  Spawn conditions: defeatedRoachkeeperChef=false |
| 5 | Eden, the Roachserver | upper | none |  | Verified | enemy | ✓ | Formerly: Roachserver 2  Spawn conditions: defeatedRoachkeeperChef=false |
| 6 | Roachserver 3 | upper | invalid |  | Verified | enemy | ✓ | Just fucks off as soon as the fight starts and never comes back.  Spawn conditions: defeatedRoachkeeperChef=false |
| 7 | Roachserver 4 | upper | invalid |  | Verified | enemy | ✓ | WHERE  these are the background dudes; you can't fight them - hero, 10/29  Spawn conditions: roachkeeperChefCorpsePrepared=true |
| 8 | Roachserver 5 | upper | invalid |  | Verified | enemy | ✓ | WHERE  these are the background dudes; you can't fight them - hero, 10/29  Spawn conditions: roachkeeperChefCorpsePrepared=true |

## Notes

minor overhaul (faydown leftledge, various shaman techs) - hutyrix, 11/26/26

## Room Images

### Connections

[![Connections for Sinner's Road Chef's Kitchen (Dust_Chef)](../00-annotations/sinner-s-road/sinner-s-road-chef-s-kitchen-connections.png)](../00-annotations/sinner-s-road/sinner-s-road-chef-s-kitchen-connections.png)

### Checks

[![Checks for Sinner's Road Chef's Kitchen (Dust_Chef)](../00-annotations/sinner-s-road/sinner-s-road-chef-s-kitchen-checks.png)](../00-annotations/sinner-s-road/sinner-s-road-chef-s-kitchen-checks.png)

### Scene

[![Scene for Sinner's Road Chef's Kitchen (Dust_Chef)](../00-annotations/sinner-s-road/sinner-s-road-chef-s-kitchen-scene.png)](../00-annotations/sinner-s-road/sinner-s-road-chef-s-kitchen-scene.png)

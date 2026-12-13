# Whispering Vaults Hell (Library_04)

**Game ID:** Library_04

**Contributors:** Rebel

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Ground | ✓ |
| S2 | Lowest Hallway | ✓ |
| S3 | Middle Hallway | ✓ |
| S4 | Upper Platform | ✓ |
| S5 | Map Room | ✓ |
| S6 | Top Hallway | ✓ |
| S7 | Upper Low Hallway | ✓ |
| S8 | Rosary Dish | ✓ |
| S9 | Left Side Shaft | ✓ |
| S10 | Lever | ✓ |
| S11 | Distant Platform | ✓ |
| S12 | This Fucking Thing | ✓ |
| S13 | Lower Horizontal Shaft | ✓ |
| S14 | Center-Right Drapefly | ✓ |
| S15 | Shortcut Box 1 | ✓ |
| S16 | Shortcut Hallway | ✓ |
| S17 | Void Mass | ✓ |
| S18 | The Platform In-Between | ✓ |
| S19 | Upper Room Shortcut | ✓ |
| S20 | Final Vertical Shaft | ✓ |
| S21 | Distant Entrance | ✓ |
| S22 | Middle Shortcut Box | ✓ |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T | Top | Map Room | [Songclave (Song_Enclave)](../choral-chambers/songclave.md) | B | Nothing |  | Verified | ✓ |  |
| HR | High Right | Distant Entrance | [Whispering Vaults Silkeater (Library_14)](whispering-vaults-silkeater.md) | L | Nothing |  | Verified | ✓ |  |
| CR | Center Right | Middle Hallway | [Whispering Vaults East To West (Library_05)](whispering-vaults-east-to-west.md) | TL | Nothing |  | Verified | ✓ |  |
| BL | Bottom Left | Lowest Hallway | [Whispering Vaults Music Box (Library_16)](whispering-vaults-music-box.md) | R | Nothing |  | Verified | ✓ |  |
| CL | Center Left | Left Side Shaft | [Trobbio Entrance (Library_13b)](trobbio-entrance.md) | R | Nothing |  | Verified | ✓ | These 2 subrooms were inverted, fixed them  - Moriko |
| LL | Low Left | Middle Hallway | [Whispering Vaults Flea Shaft (Library_01)](whispering-vaults-flea-shaft.md) | BR | Nothing |  | Verified | ✓ | These 2 subrooms were inverted, fixed them  - Moriko |
| LR | Low Right | Upper Low Hallway | [Whispering Vaults East To West (Library_05)](whispering-vaults-east-to-west.md) | BL | Nothing |  | Verified | ✓ |  |
| TR | Top Right | Top Hallway | [Whispering Vaults Jumps (Library_09)](whispering-vaults-jumps.md) | L | Activate Whispering Vaults: Switch right songlcave IN Whispering Vaults Jumps |  | Verified | ✓ |  |
| TL | Top Left | Top Hallway | [Whispering Vaults Flea Shaft (Library_01)](whispering-vaults-flea-shaft.md) | TR | Nothing |  | Verified | ✓ |  |
| BR | Bottom Right | Ground | [Vaultkeeper Cauldron Entrance (Library_10)](vaultkeeper-cauldron-entrance.md) | L | Nothing |  | Verified | ✓ |  |
| MHR | Mid High Right | Upper Platform | [Whispering Vaults Bench (Library_08)](whispering-vaults-bench.md) | L | Nothing |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ST | Shortcut Time | Ground | Shortcut Box 1 | Run Right OR Dash Right OR Clawline Right OR Sharpdart OR Scuttlebrace OR Ledge Grab Right OR Cling Grip Right OR Faydown Cloak OR Drifter's Cloak OR Silk Soar OR Easy [Beast, Shaman] Pogo OR Easy Enemy Pogo OFF [Vaultborn, Vaultkeeper, Lampbearer] |  | Verified | ✓ |  |
| ST | Shortcut Time | Shortcut Box 1 | Ground | Nothing (Fall) |  | Verified | ✓ |  |
| STE | Shortcut Time, Extended | Shortcut Box 1 | This Fucking Thing | (Faydown Cloak AND (Ledge Grab Right OR Cling Grip Right OR Easy [Shaman] Pogo)) OR Silk Soar OR Activate Optional Fuckass Shortcut Box |  | Verified | ✓ |  |
| STE | Shortcut Time, Extended | This Fucking Thing | Shortcut Box 1 | Nothing (Fall) |  | Verified | ✓ |  |
| A1 | First Ascent | This Fucking Thing | Lowest Hallway | (Activate Fuckass Shortcut Box I Forgot About AND (Silk Soar OR Ledge Grab Left OR Faydown Cloak OR Cling Grip Either OR Easy [Shaman] Pogo)) |  | Verified | ✓ |  |
| A1 | First Ascent | Lowest Hallway | This Fucking Thing | Activate Fuckass Shortcut Box I Forgot About |  | Verified | ✓ |  |
| HT | Hallway Transition | Lowest Hallway | Upper Low Hallway | Silk Soar OR Easy Enemy Pogo OFF [Drapemite] OR Ledge Grab Right OR Faydown Cloak OR Sprint OR Cling Grip Right OR Scuttlebrace |  | Verified | ✓ |  |
| HT | Hallway Transition | Upper Low Hallway | Lowest Hallway | Nothing (Fall) |  | Verified | ✓ |  |
| RV | Right Vertical | Upper Low Hallway | Lower Horizontal Shaft | Activate Right Vertical Shaft Shortcut Box AND (Cling Grip Right OR Silk Soar OR (Scuttlebrace AND (Sharpdart OR Clawline Left OR Faydown Cloak))) |  | Verified | ✓ |  |
| RV | Right Vertical | Lower Horizontal Shaft | Upper Low Hallway | Nothing (Fall) |  | Verified | ✓ |  |
| RVR | Right Vertical (Rosaries) | Upper Low Hallway | Rosary Dish | (Activate Right Vertical Shaft Shortcut Box AND (Cling Grip Right OR Silk Soar)) |  | Verified | ✓ |  |
| RVR | Right Vertical (Rosaries) | Rosary Dish | Upper Low Hallway | Nothing (Fall) |  | Verified | ✓ |  |
| LV | Left Vertical | Upper Low Hallway | Left Side Shaft | Silk Soar OR ((Run Left OR Dash Left OR Clawline Left OR Sharpdart OR Faydown Cloak) AND (Cling Grip Both OR (Faydown Cloak AND (Cling Grip Either OR Scuttlebrace OR Ledge Grab Both)))) |  | Verified | ✓ |  |
| LV | Left Vertical | Left Side Shaft | Upper Low Hallway | Nothing (Fall) |  | Verified | ✓ |  |
| SVR | Small Vertical (Rosaries) | Rosary Dish | Lower Horizontal Shaft | (Activate Right Vertical Shaft Shortcut Box AND (Cling Grip Right OR Silk Soar)) |  | Verified | ✓ |  |
| SVR | Small Vertical (Rosaries) | Lower Horizontal Shaft | Rosary Dish | Nothing (Fall) |  | Verified | ✓ |  |
| LLA | Left Lever Access | Left Side Shaft | Lever | Silk Soar OR Clawline Left OR Sharpdart x 1 OR ((Run Left OR Dash Left OR Drifter's Cloak) AND (Ledge Grab Left OR Cling Grip Left)) |  | Verified | ✓ |  |
| LLA | Left Lever Access | Lever | Left Side Shaft | Nothing (Fall) |  | Verified | ✓ |  |
| RLA | Right Lever Access | Lever | Lower Horizontal Shaft | Nothing (Jump) |  | Verified | ✓ |  |
| RLA | Right Lever Access | Lower Horizontal Shaft | Lever | Silk Soar OR Clawline Left OR Sharpdart x 1 OR ((Run Left OR Dash Left OR Drifter's Cloak) AND (Ledge Grab Left OR Cling Grip Left)) |  | Verified | ✓ |  |
| URA | Upper Room Access | Lever | Middle Hallway | Activate Whispering Vaults: YOU SHALL pass actually you can pass now AND (Silk Soar OR Faydown Cloak OR Cling Grip Either OR Ledge Grab Either) |  | Verified | ✓ |  |
| URA | Upper Room Access | Middle Hallway | Lever | Activate Whispering Vaults: YOU SHALL pass actually you can pass now |  | Verified | ✓ |  |
| URH | Upper Room Hallways | Middle Hallway | Shortcut Hallway | (Silk Soar OR Cling Grip Either OR easy Scuttlebrace) |  | Verified | ✓ |  |
| URH | Upper Room Hallways | Shortcut Hallway | Middle Hallway | Activate Hell Room Box Shortcut Thing OR (Silk Soar OR Cling Grip Right OR medium scuttlebrace OR (Faydown Cloak AND (Ledge Grab Right OR cling grip left OR medium shaman pogo OR medium plasmium stall OR medium beast reserve bind stall))) |  | Verified | ✓ |  |
| DFS | Drapefly From Shortcut | Shortcut Hallway | Center-Right Drapefly | Silk soar OR Cling Grip Right  OR (Faydown Cloak AND (Ledge Grab Right OR cling grip left OR easy pogo off Vaultkeeper)) OR (easy [shaman,reaper] pogo AND (cling grip left OR ledge grab right) AND easy pogo off Vaultkeeper) OR (easy scuttlebrace AND (easy shaman pogo OR easy [flea brew,rune rage,air heal] stall OR easy pogo off Vaultkeeper)) OR (activate hell room box shortcut thing AND (easy scuttlebrace OR (proficient movement (box pogo) AND (easy [hunter,reaper,beast,architect,shaman] pogo OR easy naked pogo OR (easy [wanderer,witch] pogo AND ledge grab right))))) |  | Verified | ✓ |  |
| DFH | Drapefly From Hallway | Middle Hallway | Center-Right Drapefly | (Silk Soar OR Cling Grip Either OR easy Scuttlebrace) |  | Verified | ✓ |  |
| DFS | Drapefly From Shortcut | Center-Right Drapefly | Shortcut Hallway | Nothing (Fall) |  | Verified | ✓ |  |
| DFH | Drapefly From Hallway | Center-Right Drapefly | Middle Hallway | Nothing (Fall) |  | Verified | ✓ |  |
| AFC | Ascend From Center | Shortcut Hallway | Upper Platform | (Faydown Cloak AND Ledge Grab Left) OR Cling Grip Left OR SIlk Soar |  | Verified | ✓ |  |
| AFC | Ascend From Center | Upper Platform | Shortcut Hallway | Nothing (Fall) |  | Verified | ✓ |  |
| GVM | Get To Void Mass | Upper Platform | Void Mass | Faydown Cloak OR Cling Grip Left OR Scuttlebrace OR Silk Soar |  | Verified | ✓ |  |
| USA | Upper Area Shortcut Access | Upper Platform | Upper Room Shortcut | Silk Soar OR (Cling Grip Left AND (Faydown Cloak OR Drifter's Cloak OR Clawline Right OR Run Right OR Dash Right OR Sharpdart OR Scuttlebrace)) |  | Verified | ✓ |  |
| USA | Upper Area Shortcut Access | Upper Room Shortcut | Upper Platform | Nothing (Fall) |  | Verified | ✓ |  |
| USU | Upper Area Shortcut Usage | Upper Room Shortcut | The Platform In-Between | Activate Upper Area Shortcut And Movement Box AND ((Faydown Cloak AND Ledge Grab Either) OR Cling Grip Right OR Silk Soar) |  | Verified | ✓ |  |
| USU | Upper Area Shortcut Usage | The Platform In-Between | Upper Room Shortcut | Activate Upper Area Shortcut And Movement Box |  | Verified | ✓ |  |
| URT | Upper Area Regular Transition | Upper Platform | The Platform In-Between | ((Run Left OR Clawline Left OR Sharpdart OR Dash Left) AND Faydown Cloak AND (Cling Grip Either OR Ledge Grab Right)) |  | Verified | ✓ |  |
| URT | Upper Area Regular Transition | The Platform In-Between | Upper Platform | Nothing (Fall) |  | Verified | ✓ |  |
| FA | Finalizing Ascent | The Platform In-Between | Final Vertical Shaft | Silk Soar OR Cling Grip Left OR Scuttlebrace OR (Activate Upper Area Shortcut And Movement Box AND Faydown Cloak AND Proficient Movement (Box Pogo)) |  | Verified | ✓ |  |
| FA | Finalizing Ascent | Final Vertical Shaft | The Platform In-Between | Nothing (Fall) |  | Verified | ✓ |  |
| DPL | Detour To Path To Lever | The Platform In-Between | Distant Platform | Silk Soar OR (Cling Grip Both AND Activate Upper Area Shortcut And Movement Box) OR (Faydown Cloak AND Cling Grip Right) OR (Faydown Cloak AND Activate Upper Area Shortcut And Movement Box  AND Proficient Movement (Box Pogo)) |  | Verified | ✓ | pogoing the box will send it down |
| DPL | Detour To Path To Lever | Distant Platform | The Platform In-Between | Nothing (Fall) |  | Verified | ✓ |  |
| DTL | Detour To Lever | The Platform In-Between | Distant Entrance | (Activate Whispering Vaults: Long Side Shortcut Lever AND (Faydown Cloak OR Cling Grip Right OR Scuttlebrace)) |  | Verified | ✓ |  |
| DTL | Detour To Lever | Distant Entrance | The Platform In-Between | Activate Whispering Vaults: Long Side Shortcut Lever |  | Verified | ✓ |  |
| THA | Top Horizontal Ascent | Final Vertical Shaft | Distant Platform | ( ( Sharpdart OR Clawline Right OR Run Right )  AND Faydown Cloak )  OR  ( Dash Right AND Faydown Cloak AND  ( Cling Grip Right OR Ledge Grab Right ) )  OR  ( ( Sharpdart OR Clawline Right )  AND  ( Drifter's Cloak AND ( Cling Grip Right OR Ledge Grab Right ) ) )  OR  ( Activate Upper Area Shortcut And Movement Box  AND  ( ( ( Dash Right OR Run Right OR Clawline Right OR Sharpdart )  AND  Ledge Grab Right )  OR  Cling Grip Right  OR  Faydown Cloak ) ) |  | Verified | ✓ | readable now. |
| THA | Top Horizontal Ascent | Distant Platform | Final Vertical Shaft | Swift Step 2 Left OR (Faydown Cloak AND Ledge Grab Left) OR Cling Grip Left OR Sharpdart OR Clawline Left OR Silk Soar OR Scuttlebrace OR (Activate Upper Area Shortcut And Movement Box AND (Dash Left OR (Run Left AND Ledge Grab Left))) |  | Verified | ✓ |  |
| DT | Distant Transition | Distant Platform | Distant Entrance | Nothing (Fall) |  | Verified | ✓ |  |
| DT | Distant Transition | Distant Entrance | Distant Platform | Ledge Grab Left OR Cling Grip Left OR Faydown Cloak OR Silk Soar |  | Verified | ✓ |  |
| TFE | Top Floor Entry | Final Vertical Shaft | Top Hallway | Silk Soar OR Cling Grip Either OR Scuttlebrace |  | Verified | ✓ |  |
| TFE | Top Floor Entry | Top Hallway | Final Vertical Shaft | Nothing (Fall) |  | Verified | ✓ |  |
| MT | Map Time! | Top Hallway | Map Room | (Activate Whispering Vaults: Hell Room Map Lever AND (Silk Soar OR Cling Grip Either OR (Scuttlebrace AND (Easy Enemy Pogo OFF [Scrollreader] OR Faydown Cloak OR easy shaman pogo))))  OR silk soar |  | Verified | ✓ |  |
| MT | Map Time! | Map Room | Top Hallway | Nothing (fall) |  | Verified | ✓ |  |
| UMS | Use Middle Shortcut | Shortcut Hallway | Middle Shortcut Box | Activate Hell Room Box Shortcut Thing |  | Verified | ✓ |  |
| UMS | Use Middle Shortcut | Middle Shortcut Box | Shortcut Hallway | Activate Hell Room Box Shortcut Thing |  | Verified | ✓ |  |
| AMS | Activate Middle Shortcut | Middle Hallway | Middle Shortcut Box | Silk Soar OR Faydown Cloak OR Ledge Grab Either OR Cling Grip Either |  | Verified | ✓ |  |
| AMS | Activate Middle Shortcut | Middle Shortcut Box | Middle Hallway | Nothing (Fall) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Whispering Vaults: Long Side Shortcut Lever | Distant Entrance | flip Switch Left |  | Verified | switch | ✓ |  |
| 2 | Whispering Vaults: YOU SHALL pass actually you can pass now | Lever | Flip Switch Left |  | Verified | switch | ✓ |  |
| 3 | Whispering Vaults: Hell Room Map Lever | Top Hallway | Flip Switch Up |  | Verified | switch | ✓ |  |
| 4 | Map: Whispering Vaults | Map Room | Nothing |  | Verified | collectible | ✓ |  |
| 5 | Whispering Vaults: Break Wall #5 Up | Map Room | Nothing |  | Verified | blockade | ✓ |  |
| 6 | Whispering Vaults: Rosary Dish #3 | Rosary Dish | Nothing |  | Verified | resource | ✓ |  |
| 7 | Hell Room Box Shortcut thing. | Middle Shortcut Box | Attack Right |  | Verified | logic-point | ✓ | not a proper check, for logic documentation only. |
| 8 | Fuckass Shortcut Box I Forgot About | This Fucking Thing | Attack Right |  | Verified | logic-point | ✓ | documentation only |
| 9 | Optional Fuckass Shortcut Box | Shortcut Box 1 | Attack Left |  | Verified | logic-point | ✓ | documentation only, needed for the other box logic. |
| 10 | Right Vertical Shaft Shortcut  Box | Lower Horizontal Shaft | Attack Down |  | Verified | logic-point | ✓ | documentation only |
| 11 | Upper Area Shortcut And Movement Box | Upper Room Shortcut | Attack Up |  | Verified | logic-point | ✓ | documentation only |
| 12 | reconcile enemies |  |  |  | Needs verification |  |  |  |
| 13 | Vaultborn 1 | Shortcut Hallway | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |
| 14 | Vaultborn 2 | Middle Hallway | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |
| 15 | Vaultborn 3 | Lower Horizontal Shaft | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |
| 16 | Vaultborn 4 | Left Side Shaft | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |
| 17 | Vaultborn 5 | Left Side Shaft | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |
| 18 | Vaultborn 6 | Ground | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | used for a pogo, pls fix RNG |
| 19 | Drapefly 1 | Middle Hallway | none |  | Verified | enemy | ✓ |  |
| 20 | Vaultkeeper 1 | Shortcut Hallway | nada |  | Verified | enemy | ✓ |  |
| 21 | Lampbearer 1 | Ground | free |  | Verified | enemy | ✓ |  |
| 22 | Vaultkeeper 2 | Ground | nothing |  | Verified | enemy | ✓ |  |
| 23 | Drapemite 1 | Shortcut Box 1 | free |  | Verified | enemy | ✓ |  |
| 24 | Drapemite 2 | Lowest Hallway | zilch |  | Verified | enemy | ✓ |  |
| 25 | Drapemite 3 | Distant Entrance | nothing |  | Verified | enemy | ✓ |  |
| 26 | Drapemite 4 | The Platform In-Between | nada |  | Verified | enemy | ✓ |  |
| 27 | Drapefly 2 | Center-Right Drapefly | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 28 | Lampbearer 2 | Left Side Shaft | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 29 | Lampbearer 3 | The Platform In-Between | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 30 | Scrollreader 1 | Top Hallway | Normal World Spawn |  | Verified | enemy | ✓ |  |
| 31 | Void Mass 1 | Void Mass | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 32 | Void Mass 2 | Lower Horizontal Shaft | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 33 | Lampbearer 4 | Middle Hallway | Black Thread World Spawn |  | Verified | enemy | ✓ |  |
| 34 | Vaultborn 7 | Ground | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ | used for a pogo, pls fix RNG |
| 35 | Vaultborn 8 | Upper Platform | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |
| 36 | Vaultborn 9 | The Platform In-Between | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |
| 37 | Vaultborn 10 | Middle Hallway | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |
| 38 | Vaultborn 11 | Final Vertical Shaft | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |
| 39 | Vaultborn 12 | Lowest Hallway | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |
| 40 | Vaultborn 13 | Distant Platform | activate Whispering Vaults: Release the mosquitoes IN whispering vaults vaultborn lever |  | Verified | enemy | ✓ |  |

## Notes

UP TO DATE!!!!! (Pre SoS)
-masochists, please map skips at your earliest convenience (read: suffering) please and thank you.
i hate. this fucking. room. die.

## Room Images

### Connections

[![Connections for Whispering Vaults Hell (Library_04)](../00-annotations/whispering-vaults/whispering-vaults-hell-connections.png)](../00-annotations/whispering-vaults/whispering-vaults-hell-connections.png)

### Checks

[![Checks for Whispering Vaults Hell (Library_04)](../00-annotations/whispering-vaults/whispering-vaults-hell-checks.png)](../00-annotations/whispering-vaults/whispering-vaults-hell-checks.png)

### Scene

[![Scene for Whispering Vaults Hell (Library_04)](../00-annotations/whispering-vaults/whispering-vaults-hell-scene.png)](../00-annotations/whispering-vaults/whispering-vaults-hell-scene.png)

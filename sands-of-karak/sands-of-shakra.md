# Sands of Shakra (Coral_40)

**Game ID:** Coral_40

**Contributors:** Pyxl, Hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | right entrance | ✓ |
| S2 | shakra spot | ✓ |
| S3 | left conchy spiky cache | ✓ |
| S4 | right conchy spiky cache | ✓ |
| S5 | shakra has eyeballs | ✓ |

- **shakra spot:** added subroom so this errors out in the export until the mapping logic is added to allow for spike pogo
- **shakra has eyeballs:** she has perceived you

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | right1 | right entrance | [Sands of Karak Tall Centre Room (Coral_35b)](sands-of-karak-tall-centre-room.md) | ULL | None |  | Verified | ✓ |  |
| MS | map shop | shakra spot | [Shakra Shop](../wish-shop-menus/shakra-shop.md) | SK | None |  | Verified | ✓ | not a real transition - virtual transition to represent shakra shop access  all shop requirements within, including soul |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CNC | Connector | right entrance | shakra spot | spike pogo OR dash left OR (run left AND easy air bind stall AND (ledge grab left OR cling grip left)) |  | Verified | ✓ |  |
| CNC | Connector | shakra spot | right entrance | spike pogo OR dash right OR run right OR (medium air bind stall AND medium naked pogo AND ledge grab right) |  | Verified | ✓ |  |
| LSB | Left Shakra Break | shakra spot | left conchy spiky cache | faydown OR (Cling grip Left AND hit right) OR Silk Soar OR easy [thread storm,rune rage,sting shard, curveclaw,conchcutter,voltvessels] use OR medium [rune rage,threefold pin,pimpillo,rosary cannon] use OR shaman hit up OR easy witch heal stall   OR CBT throwing ring use |  | Verified | ✓ | Easy beast charge is frame dependent? Idk |
| RSB | Right Shakra Break | shakra spot | right conchy spiky cache | faydown OR (Cling grip Left AND hit right) OR Silk Soar OR easy [thread storm,rune rage,sting shard, curveclaw,conchcutter,voltvessels] use OR medium [rune rage,threefold pin,pimpillo,rosary cannon] use OR shaman hit up OR easy witch heal stall  OR Easy beast charge OR CBT throwing ring use |  | Verified | ✓ |  |
| CRS | Can Reach Shakra | shakra spot | shakra has eyeballs | none |  | Verified | ✓ | if you can reach her, she can see you |
| CHS | Can Hear Shakra | right entrance | shakra has eyeballs | elite ball knowledge AND easy hazard respawn |  | Verified | ✓ | if you can't reach her, she can... hear you? |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Left Karak Shakra Conchy Shell Shard Cache | left conchy spiky cache | none |  | Verified | resource | ✓ | Archi drops them checks down so they are obrainable no matter what  Formerly: Shell Shard Cache: Sands of Karak #9 |
| 2 | Right Karak Shakra Conchy Shell Shard Cache | right conchy spiky cache | none |  | Verified | resource | ✓ | Formerly: Shell Shard Cache: Sands of Karak #10 |
| 3 | See Shakra in Sands of Karak | shakra has eyeballs | soul of shakra |  | Verified | event | ✓ | Shakra will start selling you the map at other locations if you get within close enough proximity. No need to talk to her. |

## Notes

Conchy spiky!

## Room Images

### Connections

[![Connections for Sands of Shakra (Coral_40)](../00-annotations/sands-of-karak/sands-of-shakra-connections.png)](../00-annotations/sands-of-karak/sands-of-shakra-connections.png)

### Checks

[![Checks for Sands of Shakra (Coral_40)](../00-annotations/sands-of-karak/sands-of-shakra-checks.png)](../00-annotations/sands-of-karak/sands-of-shakra-checks.png)

### Scene

[![Scene for Sands of Shakra (Coral_40)](../00-annotations/sands-of-karak/sands-of-shakra-scene.png)](../00-annotations/sands-of-karak/sands-of-shakra-scene.png)

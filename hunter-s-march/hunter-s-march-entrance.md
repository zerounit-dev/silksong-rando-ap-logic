# Hunter's March Entrance (Ant_02)

**Game ID:** Ant_02

**Contributors:** herounit

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | before door | ✓ |
| S2 | after door | ✓ |

## Explanations

| Name | Reference | Notes |
| --- | --- | --- |
| [Shell Shard Snipe](https://www.youtube.com/watch?v=Ija-qjK4v5E) | Shell Shard Snipe | Why&#44; Nio&#63; |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | left1 | before door | [The Marrow Jail Pathway (Bone_08)](../the-marrow/the-marrow-jail-pathway.md) | MR | none |  | Verified | ✓ |  |
| R | right1 | after door | [Hunter's March Pogo Intro (Ant_03)](hunter-s-march-pogo-intro.md) | L | none |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FG | fight grunt | before door | after door | defeat Skarrgard the March Gatekeeper |  | Verified | ✓ | test |
| FG | fight grunt | after door | before door | defeat Skarrgard the March Gatekeeper |  | Verified | ✓ | test  the gate doesn't appear until the Skarrgard spots you, so nothing is required to go this way  Needs testing, maybe enemy souls changes this |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | shell shard cache hunter's march 1 | after door | ledge grab either OR cling grip either OR faydown cloak OR silk soar OR &#40;medium stepjump AND hard delvers drill stall&#41; OR &#40;hard beast bind stall AND hard plasmium stall&#41; OR easy &#91;voltvessels&#44;pimpillo&#44;sting shard&#44;thread storm&#44;rune rage&#93; use OR medium &#91;conchcutter&#93; use OR hard throwing ring use (see [Shell Shard Snipe](https://www.youtube.com/watch?v=Ija-qjK4v5E)) |  | Verified | collectible | ✓ | hoping that these are labeled the correct way around |
| 2 | shell shard cache hunter's march 2 | after door | ledge grab either OR cling grip either OR faydown cloak OR silk soar OR &#40;medium stepjump AND hard delvers drill stall&#41; OR &#40;hard beast bind stall AND hard plasmium stall&#41; OR easy &#91;voltvessels&#44;pimpillo&#44;sting shard&#44;thread storm&#44;rune rage&#93; use OR medium &#91;conchcutter&#93; use OR medium beast charge OR shaman longclaw up OR &#40;medium beast bind stall AND beast longclaw up&#41; OR easy witch bind stall &#40;hit the shards with bind&#41; OR hard throwing ring use (see [Shell Shard Snipe](https://www.youtube.com/watch?v=Ija-qjK4v5E)) |  | Verified | collectible | ✓ | rip pale nails + shaman stalls |
| 3 | Skarrgard the March Gatekeeper | before door | none |  | Verified | miniboss | ✓ | Interesting. His FSM has something about having dash in it.  FSM Boolean flags: hasDash |

## Notes

removed 'checks alcove' subroom to account for using tools from bottom

## Room Images

### Connections

[![Connections for Hunter's March Entrance (Ant_02)](../00-annotations/hunter-s-march/hunter-s-march-entrance-connections.png)](../00-annotations/hunter-s-march/hunter-s-march-entrance-connections.png)

### Checks

[![Checks for Hunter's March Entrance (Ant_02)](../00-annotations/hunter-s-march/hunter-s-march-entrance-checks.png)](../00-annotations/hunter-s-march/hunter-s-march-entrance-checks.png)

### Scene

[![Scene for Hunter's March Entrance (Ant_02)](../00-annotations/hunter-s-march/hunter-s-march-entrance-scene.png)](../00-annotations/hunter-s-march/hunter-s-march-entrance-scene.png)

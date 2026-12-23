# Mount Fay Magnetite Outcropping (Peak_05e)

**Game ID:** Peak_05e

**Contributors:** Pyxl, Hutyrix

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Left Exit | ✓ |
| S2 | Brightvein | ✓ |
| S3 | Right Exit | ✓ |
| S4 | Brightvein Right | ✓ |
| S5 | Fishing Spot 1 | ✓ |
| S6 | Fishing Spot 2 | ✓ |

## Explanations

| Name | Reference | Notes |
| --- | --- | --- |
| [Voltwater Pogo &#45; Access to Brightvein](https://youtu.be/yq8Qk_qPaRY) | Voltwater Pogo Brightvein Access | CBT for the time being&#46; Will be probably nerfed&#46; |

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UR | right2 | Brightvein Right | [Brightvein Entrance (Peak_06b)](brightvein-entrance.md) | L | none |  | Verified | ✓ |  |
| LR | right1 | Right Exit | [Mount Fay Shakra (Peak_02)](mount-fay-shakra.md) | UL | None |  | Verified | ✓ |  |
| L | left1 | Left Exit | [Mount Fay Frozen Flea (Peak_05c)](mount-fay-frozen-flea.md) | R | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IL | Ice Lake | Right Exit | Left Exit | Swim OR ( ( Sprint Left OR Clawline Left OR Faydown Cloak OR ( Drifters Cloak AND Dash Left ) OR Sharpdart ) AND intended Pogo off mnemonid ) |  | Verified | ✓ |  |
| IL | Ice Lake | Left Exit | Right Exit | Swim OR ( ( Sprint Right OR Clawline Right OR Faydown Cloak OR ( Drifters Cloak AND Dash Right ) OR Sharpdart )  AND intended Pogo off mnemonid ) |  | Verified | ✓ |  |
| BRL | Brightvein Left | Brightvein | Left Exit | easy [thread storm,voltvessels] use AND ((( Drifters Cloak OR Dash Left OR Clawline Left OR Faydown Cloak OR Sharpdart ) AND intended Pogo off mnemonid ) OR Swim) |  | Verified | ✓ | YOU NEED SOMETHING TO BREAK ROCK FROM THE OTHER SIDE.  only known way at this moment is voltvessels OR thread storm |
| BRL | Brightvein Left | Left Exit | Brightvein | &#40; Silk Soar AND &#40; Swim OR &#40; &#40; Clawline Right OR Faydown Cloak OR &#40; Dash Right AND Drifters Cloak &#41; &#41; AND intended Pogo off mnemonid &#41; &#41; &#41;  OR &#40;CBT wanderer voltwater pogo x 3 AND faydown&#41; (see [Voltwater Pogo &#45; Access to Brightvein](https://youtu.be/yq8Qk_qPaRY))  OR &#40;hard hunter voltwater pogo x 2 AND faydown AND dash left&#41; |  | Verified | ✓ | old voltwater pogo syntax:  OR (medium wanderer voltwater pogo x 5 AND dash left AND faydown) OR (hard wanderer voltwater pogo x 3 AND faydown) OR (CBT hunter voltwater pogo x 3 AND faydown (DO NOT TRY THIS AT HOME))  All listed here is possible, but decided to not include in logic |
| BRR | Brightvein Right | Right Exit | Brightvein | &#40; Silk Soar AND &#40; Swim OR &#40; &#40; Clawline Left OR Faydown Cloak OR &#40; Dash Left AND Drifters Cloak &#41; &#41; AND intended Pogo off mnemonid &#41; &#41; &#41;  OR &#40;CBT wanderer voltwater pogo x 3 AND faydown&#41; (see [Voltwater Pogo &#45; Access to Brightvein](https://youtu.be/yq8Qk_qPaRY)) |  | Verified | ✓ | ^^^ Same applies here. |
| BRR | Brightvein Right | Brightvein | Right Exit | easy [thread storm,voltvessels] use AND (( (Drifters Cloak OR Dash Right OR Clawline Right OR Faydown Cloak OR Sharpdart)  AND intended Pogo off mnemonid ) OR Swim ) |  | Verified | ✓ | YOU NEED SOMETHING TO BREAK ROCK FROM THE OTHER SIDE.  only known ways at this moment are voltvessels OR thread storm |
| BRC | Brightvein Connector | Brightvein | Brightvein Right | Faydown Cloak OR Clawline Right OR Dash Right |  | Verified | ✓ |  |
| BRC | Brightvein Connector | Brightvein Right | Brightvein | attack left AND ( (swim AND easy damage boost x 2) OR faydown OR drifters OR run left OR sharpdart OR clawline left x 1 OR flea brew jump OR easy voltvessels stall x 2) |  | Verified | ✓ |  |
| F1 | Fishing 1 | Brightvein | Fishing Spot 1 | None |  | Verified |  |  |
| F2 | Fishing 2 | Brightvein Right | Fishing Spot 1 | None |  | Verified |  |  |
| F3 | Fishing 3 | Left Exit | Fishing Spot 2 | None |  | Verified |  |  |
| F4 | Fishing 4 | Right Exit | Fishing Spot 2 | None |  | Verified |  |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Magnetite Outcrop | Brightvein | None |  | Verified | lore | ✓ | Lore thingy not included rn  It is included rn. Another subroom had to be created for entrance rando compatibility. |
| 2 | Mnemonid 1 | Left Exit | None |  | Verified | enemy | ✓ |  |
| 3 | Mnemonid 2 | Right Exit | faydown OR (swim AND easy damage boost x 1) OR drifters OR run left OR clawline left x 1 OR sharpdart OR easy [beast,architect] pogo OR easy [silkspear,pale nails,straight pin,threefold pin, sting shard,longpin,curveclaw,throwing ring,pimpillo,conchcutter,silkshot original,deep docks silkshot, underworks silkshot,voltvessels,rosary cannon] use |  | Verified | enemy | ✓ | old logic: none added by Hutyrix 11/29/26 |
| 4 | Fishing Spot 1 — Peak High | Fishing Spot 1 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |
| 5 | Fishing Spot 2 — Peak Mid | Fishing Spot 2 | go fishing OR go plasmium fishing |  | Verified | reelbugs | ✓ |  |

## Notes

minor overhaul, including ER magnetite support, req tools for reverse rock destruction, and soarless brightvein support - Hutyrix, 11/29/26

## Room Images

### Connections

[![Connections for Mount Fay Magnetite Outcropping (Peak_05e)](../00-annotations/mount-fay/mount-fay-magnetite-outcropping-connections.png)](../00-annotations/mount-fay/mount-fay-magnetite-outcropping-connections.png)

### Checks

[![Checks for Mount Fay Magnetite Outcropping (Peak_05e)](../00-annotations/mount-fay/mount-fay-magnetite-outcropping-checks.png)](../00-annotations/mount-fay/mount-fay-magnetite-outcropping-checks.png)

### Scene

[![Scene for Mount Fay Magnetite Outcropping (Peak_05e)](../00-annotations/mount-fay/mount-fay-magnetite-outcropping-scene.png)](../00-annotations/mount-fay/mount-fay-magnetite-outcropping-scene.png)

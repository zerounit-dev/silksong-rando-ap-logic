# Putrified Ducts Pharloom Bay Entrance (Bay_05)

**Game ID:** Bay_05

**Contributors:** Pyxl

## Subrooms

| No. | Subroom | Annotated |
| --- | --- | --- |
| S1 | Top left | ✓ |
| S2 | Pharlid Platform top | ✓ |
| S3 | Lower pale lake left | ✓ |
| S4 | Lower pale lake right | ✓ |
| S5 | Lower left roof pharlid | ✓ |
| S6 | Below the lake left | ✓ |
| S7 | Below the lake | ✓ |
| S8 | Between breakable floors | ✓ |
| S9 | Fake dead end | ✓ |
| S10 | Fake dead end wall | ✓ |
| S11 | Fake dead end 2 | ✓ |
| S12 | Big money room | ✓ |
| S13 | Fake dead end wall 3 | ✓ |
| S14 | Other breakable floor room | ✓ |
| S15 | Lower exit | ✓ |

- **Fake dead end wall:** This wall is breakable from both sides

## Room Transitions

| Alias | Name | From subroom | Destination | Destination alias | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| L | Left1 | Top left | [Fleatopia (Aqueduct_05)](fleatopia.md) | R | None |  | Verified | ✓ |  |
| F | Bot1 | Lower exit | [Pharloom Bay Upper (Bay_02)](../pharloom-bay/pharloom-bay-upper.md) | T1 | None |  | Verified | ✓ |  |

## Subroom Connections

| Alias | Name | Source | Destination | Requirements | TODO | Verification | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UE | Upper exit | Top left | Pharlid Platform top | Swim |  | Verified | ✓ |  |
| UE | Upper exit | Pharlid Platform top | Top left | Hard [wanderer,hunter,seafarer] voltvessels water pogo x 3 OR Rosary cannon pogo |  | Verified | ✓ |  |
| LLL | Lower Lake Left | Pharlid Platform top | Lower pale lake left | Swim OR Dash left OR faydown cloak OR drifters cloak OR clawline left OR sharpdart x 1 OR scuttlebrace OR easy hunter pogo OR easy wanderer charge OR easy reaper pogo OR easy beast pogo OR easy witch pogo OR easy architect pogo OR medium seafarer pogo OR easy voltvessels stall OR easy flintslate stall OR easy plasmium stall OR easy flea brew stall OR easy rune rage stall OR easy air bind stall OR easy thread storm stall OR easy cross stitch stall OR easy pale nails stall |  | Verified | ✓ |  |
| LLL | Lower Lake Left | Lower pale lake left | Pharlid Platform top | Rosary cannon pogo |  | Verified | ✓ | potential volt water pogo but might be too high  I'll try in a few days from now on -Hutyrix |
| LLR | Lower Lake Right | Pharlid Platform top | Lower pale lake right | Swim OR clawline right OR drifters OR faydown cloak OR medium [wanderer,hunter,seafarer] voltvessels water pogo x 2 OR sharpdart |  | Verified | ✓ |  |
| LLR | Lower Lake Right | Lower pale lake right | Pharlid Platform top | Rosary cannon pogo |  | Verified | ✓ |  |
| LC | Lake crossing | Lower pale lake left | Lower pale lake right | Swim OR clawline right x 3 OR medium [hunter,wanderer,seafarer] voltvessels water pogo x 3 OR ( sprint right AND Faydown cloak AND Drifters cloak ) |  | Verified | ✓ |  |
| LC | Lake crossing | Lower pale lake right | Lower pale lake left | Swim OR clawline left x 3 OR medium [hunter,wanderer,seafarer] voltvessels water pogo x 3 OR ( sprint left AND Faydown cloak AND Drifters cloak ) |  | Verified | ✓ |  |
| RP | Roof pharlid left | Lower pale lake left | Lower left roof pharlid | None |  | Verified | ✓ |  |
| RP | Roof pharlid left | Lower left roof pharlid | Lower pale lake left | silk soar |  | Verified | ✓ |  |
| LRP | Lower Roof pharlid left | Lower left roof pharlid | Below the lake left | none |  | Verified | ✓ |  |
| LRP | Lower Roof pharlid left | Below the lake left | Lower left roof pharlid | Faydown cloak AND cling grip right |  | Verified | ✓ |  |
| BTL | Below the lake | Below the lake left | Below the lake | Swim OR sprint right OR dash right OR drifters cloak OR faydown cloak OR clawline right OR sharpdart OR scuttlebrace OR easy hunter pogo OR easy wanderer charge OR easy Reaper charge OR easy beast pogo OR easy architect pogo OR easy witch charge OR medium shaman pogo OR easy seafarer charge OR easy plasmium stall OR easy flea brew stall |  | Verified | ✓ |  |
| BTL | Below the lake | Below the lake | Below the lake left | Sprint left OR dash left OR drifters cloak OR faydown cloak OR clawline left OR sharpdart OR easy beast pogo |  | Verified | ✓ |  |
| LRD | Lower RIght drop | Below the lake | Lower pale lake right | faydown cloak AND cling grip either AND medium [hunter,wanderer,seafarer] voltvessels water pogo x 1 |  | Verified | ✓ |  |
| LRD | Lower RIght drop | Lower pale lake right | Below the lake | None |  | Verified | ✓ |  |
| BBF | Between breakable floors | Below the lake | Between breakable floors | prereq Pharloom bay breakable floor below lake |  | Verified | ✓ |  |
| BBF | Between breakable floors | Between breakable floors | Below the lake | prereq Pharloom bay breakable floor below lake AND ( faydown cloak AND ( cling grip right OR scuttlebrace ) ) |  | Verified | ✓ |  |
| FD1 | Fake dead end 1 | Between breakable floors | Fake dead end | prereq Pharloom bay between breakable floors floor |  | Verified | ✓ |  |
| FD1 | Fake dead end 1 | Fake dead end | Between breakable floors | Prereq Pharloom bay between breakable floors floor AND ( Silk soar OR ( Faydown cloak AND ( cling grip either OR Scuttlebrace ) ) ) |  | Verified | ✓ |  |
| DWL | Dead end wall 1 left | Fake dead end 2 | Fake dead end wall | Silk soar |  | Verified | ✓ |  |
| DWR | Dead end wall 1 right | Fake dead end | Fake dead end wall | None |  | Verified | ✓ |  |
| DED | Dead ends | Fake dead end | Fake dead end 2 | prereq fake dead end wall |  | Verified | ✓ |  |
| DED | Dead ends | Fake dead end 2 | Fake dead end | prereq fake dead end wall AND silk soar |  | Verified | ✓ |  |
| BM | Big Money | Fake dead end 2 | Big money room | prereq Fake dead end wall 2 |  | Verified | ✓ |  |
| BM | Big Money | Big money room | Fake dead end 2 | prereq Fake dead end wall 2 |  | Verified | ✓ |  |
| WDL | Dead end wall 3 left | Fake dead end 2 | Fake dead end wall 3 | none |  | Verified | ✓ |  |
| WDR | Dead end wall 3 Right | Other breakable floor room | Fake dead end wall 3 | None |  | Verified | ✓ |  |
| OBF | Other breakable floor room | Fake dead end 2 | Other breakable floor room | Prereq fake dead end wall 3 |  | Verified | ✓ |  |
| OBF | Other breakable floor room | Other breakable floor room | Fake dead end 2 | Prereq fake dead end wall 3 |  | Verified | ✓ |  |
| TE | The exit | Other breakable floor room | Lower exit | prereq other breakable floor |  | Verified | ✓ |  |
| TE | The exit | Lower exit | Other breakable floor room | prereq other breakable floor AND ( cling grip either OR scuttlebrace OR silk soar OR faydown cloak ) |  | Verified | ✓ |  |

## Check Locations

| No. | Check | Subroom | Requirements | TODO | Verification | Location Type | Annotated | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Pharloom bay breakable floor below lake | Below the lake | None |  | Verified | blockade | ✓ |  |
| 2 | Pharloom bay between breakable floors floor | Between breakable floors | None |  | Verified | blockade | ✓ |  |
| 3 | Fake dead end wall | Fake dead end wall | None |  | Verified | blockade | ✓ |  |
| 4 | Fake dead end wall 2 | Fake dead end 2 | None |  | Verified | blockade | ✓ |  |
| 5 | Fake dead end wall 3 | Fake dead end wall 3 | None |  | Verified | blockade | ✓ |  |
| 6 | Putrified ducts shell shard cache pharloom bay entrance 1 | Big money room | None |  | Verified | resource | ✓ |  |
| 7 | Putrified ducts shell shard cache pharloom bay entrance 2 | Big money room | None |  | Verified | resource | ✓ |  |
| 8 | Putrified ducts rosary cache pharloom bay entrance | Big money room | None |  | Verified | resource | ✓ |  |
| 9 | Other breakable floor | Other breakable floor room | None |  | Verified | blockade | ✓ |  |
| 10 | Pharlid Diver 1 | Below the lake left | none |  | Verified | enemy | ✓ |  |
| 11 | Pharlid Diver 2 | Lower pale lake right | none |  | Verified | enemy | ✓ |  |
| 12 | Pharlid Diver 3 | Lower left roof pharlid | none |  | Verified | enemy | ✓ |  |
| 13 | Pharlid 1 | Lower pale lake left | none |  | Verified | enemy | ✓ |  |
| 14 | Pharlid 2 | Pharlid Platform top | none |  | Verified | enemy | ✓ |  |

## Notes

Sea of sorrow logic here i come

## Room Images

### Connections

[![Connections for Putrified Ducts Pharloom Bay Entrance (Bay_05)](../00-annotations/putrified-ducts/putrified-ducts-pharloom-bay-entrance-connections.png)](../00-annotations/putrified-ducts/putrified-ducts-pharloom-bay-entrance-connections.png)

### Checks

[![Checks for Putrified Ducts Pharloom Bay Entrance (Bay_05)](../00-annotations/putrified-ducts/putrified-ducts-pharloom-bay-entrance-checks.png)](../00-annotations/putrified-ducts/putrified-ducts-pharloom-bay-entrance-checks.png)

### Scene

[![Scene for Putrified Ducts Pharloom Bay Entrance (Bay_05)](../00-annotations/putrified-ducts/putrified-ducts-pharloom-bay-entrance-scene.png)](../00-annotations/putrified-ducts/putrified-ducts-pharloom-bay-entrance-scene.png)

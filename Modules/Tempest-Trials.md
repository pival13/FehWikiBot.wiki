[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/TT.py) use to create [Tempest Trials](https://feheroes.fandom.com/wiki/Tempest_Trials) event pages.

[[_TOC_]]

## Functions

### TempestTrials(mapTagId)

| Parameter | Type   |
|-----------|--------|
| mapTagId  | String |

**Return:** Dict (String, String)

----

## \_\_main\_\_

```bash
python3 TT.py [mapId | tag_update]...
```

## Internal globals

| Name            | Type          | Description |
|-----------------|---------------|-------------|
| TT_DIFFICULTIES | List (String) | |

## Internal functions

### getTTTag(mapId)

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### TTInfobox(StageEvent)

| Parameter  | Type                     |
|------------|--------------------------|
| StageEvent | [SequentialMap][] object |

**Return:** String

----

### TTMapInfobox(StageEvent, SRPGMap)

| Parameter  | Type                     |
|------------|--------------------------|
| StageEvent | [SequentialMap][] object |
| SRPGMap    | [SRPGMap][] object       |

**Return:** String

----

### TTRewards(StageEvent)

| Parameter  | Type                     |
|------------|--------------------------|
| StageEvent | [SequentialMap][] object |

**Return:** String

----

### TTUnitData(SRPGMaps, startTime)

| Parameter | Type                      |
|-----------|---------------------------|
| SRPGMaps  | List ([SRPGMap][] object) |
| startTime | String                    |

**Return:** String

----

### TTContent(StageEvent)

| Parameter  | Type                     |
|------------|--------------------------|
| StageEvent | [SequentialMap][] object |

**Return:** String

----

[SequentialMap]: /Reverse/Modules/RevTT#
[SRPGMap]: /Reverse/Modues/RevMap#
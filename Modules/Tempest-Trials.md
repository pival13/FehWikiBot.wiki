[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/TT.py) use to create [Tempest Trials](https://feheroes.fandom.com/wiki/Tempest_Trials) event pages.

[[_TOC_]]

## Functions

### TempestTrials()
&emsp;**`TempestTrials(mapTagId)`**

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

### TT_DIFFICULTIES

**Type:** List (String)

## Internal functions

### getTTTag()
&emsp;**`getTTTag(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### TTInfobox()
&emsp;**`TTInfobox(StageEvent)`**

| Parameter  | Type                     |
|------------|--------------------------|
| StageEvent | [SequentialMap][] object |

**Return:** String

----

### TTMapInfobox()
&emsp;**`TTMapInfobox(StageEvent, SRPGMap)`**

| Parameter  | Type                     |
|------------|--------------------------|
| StageEvent | [SequentialMap][] object |
| SRPGMap    | [SRPGMap][] object       |

**Return:** String

----

### TTRewards()
&emsp;**`TTRewards(StageEvent)`**

| Parameter  | Type                     |
|------------|--------------------------|
| StageEvent | [SequentialMap][] object |

**Return:** String

----

### TTUnitData()
&emsp;**`TTUnitData(SRPGMaps, startTime)`**

| Parameter | Type                      |
|-----------|---------------------------|
| SRPGMaps  | List ([SRPGMap][] object) |
| startTime | String                    |

**Return:** String

----

### TTContent()
&emsp;**`TTContent(StageEvent)`**

| Parameter  | Type                     |
|------------|--------------------------|
| StageEvent | [SequentialMap][] object |

**Return:** String

----

[SequentialMap]: /Reverse/Modules/RevTT#
[SRPGMap]: /Reverse/Modues/RevMap#
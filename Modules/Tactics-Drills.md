[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/TD.py) use to create [Tactics Drills](https://feheroes.fandom.com/wiki/Tactics_Drills) pages.

[[_TOC_]]

## Functions

### TacticsDrills()
&emsp;**`TacticsDrills(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

## \_\_main\_\_

```bash
python3 TD.py [mapId]...
```

## Internal globals

### TD_KIND

**Type:** List (String)

## Internal functions

### TDMapInfobox()
&emsp;**`TDMapInfobox(stage, field)`**

| Parameter | Type                     |
|-----------|--------------------------|
| stage     | [StagePuzzle][] object   |
| field     | [SRPGMap.field][] object |

**Return:** String

----

### TDText()
&emsp;**`TDText(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### TDUnitData()
&emsp;**`TDUnitData(SRPGMap, StageEvent)`**

| Parameter  | Type                   |
|------------|------------------------|
| SRPGMap    | [SRPGMap][] object     |
| StageEvent | [StagePuzzle][] object |

**Return:** String

----

### Solution()
&emsp;**`Solution(field)`**

| Parameter | Type                     |
|-----------|--------------------------|
| field     | [SRPGMap.field][] object |

**Return:** String

----

[StagePuzzle]: /Reverse/Modules/RevMap#
[SRPGMap]: /Reverse/Modules/RevMap#
[SRPGMap.field]: /Reverse/Modules/RevMap#
A module use to create [Tactics Drills](https://feheroes.fandom.com/wiki/Tactics_Drills) pages.

[[_TOC_]]

## Functions

### TacticsDrills(mapId)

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

| Name    | Type          | Description |
|---------|---------------|-------------|
| TD_KIND | List (String) |  |

## Internal functions

### TDMapInfobox(stage, field)

| Parameter | Type |
|-----------|------|
| stage     | [StagePuzzle](/Reverse/Modules/RevMap#) object |
| field     | [SRPGMap.field](/Reverse/Modules/RevMap#) object |

**Return:** String

----

### TDText(mapId)

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### TDUnitData(SRPGMap, StageEvent)

| Parameter  | Type |
|------------|------|
| SRPGMap    | [SRPGMap](/Reverse/Modules/RevMap#) object |
| StageEvent | [StagePuzzle](/Reverse/Modules/RevMap#) object |

**Return:** String

----

### Solution(field)

| Parameter | Type |
|-----------|------|
| field     | [SRPGMap.field](/Reverse/Modules/RevMap#) object |

**Return:** String

----

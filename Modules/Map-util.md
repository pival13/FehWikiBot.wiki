[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/mapUtil.py) holding several useful functions for generation of map and event pages.

[[_TOC_]]

## Globals

| Name    | Type          | Description |
|---------|---------------|-------------|
| WEAPONS | Dict (String, [Skill][] object) |  |
| REFINED | List (String) |  |

## Functions

### MapImage(field, simpleMap, useDebris, units)

| Parameter | Type    | Default |
|-----------|---------|---------|
| field     | [SRPGMap.Field][] object +<br>2 Lists (`{"x": Integer, "y": Integer}`) | |
| simpleMap | Boolean | False   |
| useDebris | Boolean | False   |
| units     | [SRPGMap.Units][] object | None |

**Return:** String

----

### MapInfobox(obj, restricted)

| Parameter  | Type               | Default |
|------------|--------------------|---------|
| obj        | Object (See below) |         |
| restricted | Boolean            | False   |

**Return:** String

----

### Availability(avail, notification, type)

| Parameter    | Type   | Default |
|--------------|--------|---------|
| avail        | [Availability][] object | |
| notification | String | ""      |
| type         | String | "event" |

**Return:** String

----

### MapAvailability(avail, notification, type)

| Parameter    | Type   | Default |
|--------------|--------|---------|
| avail        | [Availability][] object | |
| notification | String | None    |
| type         | String | "map"   |

**Return:** String

----

### UnitData(SRPGMap)

| Parameter | Type |
|-----------|------|
| SRPGMap   | [SRPGMap][] object |

**Return:** String

----

### InOtherLanguage(ids, mapName, reorder)

| Parameter | Type                   | Default |
|-----------|------------------------|---------|
| ids       | String / List (String) |         |
| mapName   | String                 | None    |
| reorder   | Boolean                | True    |

**Return:** String

----


## \_\_main\_\_

```bash
python3 mapUtil.py tag1 [tag2]
```

## Internal globals

| Name            | Type                                 | Description |
|-----------------|--------------------------------------|-------------|
| REFINED_TYPE    | Dict (Integer, String)               |  |
| USE_ALLY_STATS  | List (String)                        |  |
| USE_ENEMY_STATS | List (String)                        |  |
| allLanguages    | Dict (String, Dict (String, String)) |  |

## Internal functions

### needBackdrop(mapId)

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** Boolean

----

### containDebris(terrain)

| Parameter | Type                  |
|-----------|-----------------------|
| terrain   | List (List (Integer)) |

**Return:** Boolean

----

### mapTerrain(terrain, wallStyle, x, y, useDebris)

| Parameter | Type                  |
|-----------|-----------------------|
| terrain   | List (List (Integer)) |
| wallStyle | String                |
| x         | Integer               |
| y         | Integer               |
| useDebris | Boolean               |

**Return:** String

----

[Availability]: /Reverse/Modules/Util#
[Skill]: /Reverse/Modules/RevSkill#
[SRPGMap]: /Reverse/Modules/RevMap#
[SRPGMap.Field]: /Reverse/Modules/RevMap#
[SRPGMap.Units]: /Reverse/Modules/RevMap#
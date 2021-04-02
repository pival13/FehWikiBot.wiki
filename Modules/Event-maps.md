[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/EventMap.py) use to create [Event map](https://feheroes.fandom.com/wiki/Event_maps) pages.

[[_TOC_]]

## Globals

### UNITS

**Type:** Dict (String, [Person][] / [Enemy][] object)

## Functions

### readPersonalJson()
&emsp;**`readPersonalJson(file)`**

| Parameter | Type   |
|-----------|--------|
| file      | String |

**Return:** —

----

### EventMap()
&emsp;**`EventMap(mapId, kindUnitWeapon, event, notif)`**

| Parameter      | Type   | Default |
|----------------|--------|---------|
| mapId          | String |         |
| kindUnitWeapon | String | None    |
| event          | String | None    |
| notif          | String | None    |

**Return:** String

----

### EventGroup()
&emsp;**`EventGroup(mapId1, mapId2)`**

| Parameter | Type   |
|-----------|--------|
| mapId1    | String |
| mapId2    | String |

**Return:** Dict (String, String)

----

### exportEventMap()
&emsp;**`exportEventMap(mapId1, mapId2)`**

| Parameter | Type   | Default |
|-----------|--------|---------|
| mapId1    | String |         |
| mapId2    | String | None    |

**Return:** —

----


## \_\_main\_\_

```bash
python3 EventMap.py [json]
python3 EventMap.py [mapId [mapId2]]
```

```bash
python3 EventMap.py myEvent.json | python3 EventMap.py V0331 V343
```

## Internal globals

### WEAPON_TYPE

**Type:** List (String)

### MAGIC_TYPE

**Type:** List (List (String))

### BEAST_TYPE

**Type:** List (String)

## Internal functions

### getDefaultWeapon()
&emsp;**`getDefaultWeapon(unit: dict, diff: int, level: int)`**

| Parameter | Type    |
|-----------|---------|
| unit      | [Person][] / [Enemy][] object |
| diff      | Integer |
| level     | Integer |

**Return:** String

----

### EventMapInfobox()
&emsp;**`EventMapInfobox(StageEvent: dict, group: str)`**

| Parameter  | Type                  |
|------------|-----------------------|
| StageEvent | [StageEvent][] object |
| group      | String                |

**Return:** String

----

### EventUnitData()
&emsp;**`EventUnitData(StageEvent: dict, weaponKind)`**:   

| Parameter  | Type                  |
|------------|-----------------------|
| StageEvent | [StageEvent][] object |
| weaponKind | String                |

**Return:** String

[Person]: /Reverse/Modules/RevUnit#
[Enemy]: /Reverse/Modules/RevUnit#
[StageEvent]: /Reverse/Modules/RevMap#
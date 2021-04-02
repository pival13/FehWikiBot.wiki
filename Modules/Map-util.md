[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/mapUtil.py) holding several useful functions for generation of map and event pages.

[[_TOC_]]

## Globals

### WEAPONS

**Type:** Dict (String, [Skill][] object)

### REFINED

**Type:** List (String)

## Functions

### MapImage()
&emsp;**`MapImage(field, simpleMap, useDebris, units)`**

| Parameter | Type    | Default |
|-----------|---------|---------|
| field     | [SRPGMap.Field][] object +<br>2 Lists (`{"x": Integer, "y": Integer}`) | |
| simpleMap | Boolean | False   |
| useDebris | Boolean | False   |
| units     | [SRPGMap.Units][] object | None |

**Return:** String

----

### MapInfobox()
&emsp;**`MapInfobox(obj, restricted)`**

| Parameter  | Type               | Default |
|------------|--------------------|---------|
| obj        | Object (See below) |         |
| restricted | Boolean            | False   |

**Return:** String

----

### Availability()
&emsp;**`Availability(avail, notification, type)`**

| Parameter    | Type   | Default |
|--------------|--------|---------|
| avail        | [Availability][] object | |
| notification | String | ""      |
| type         | String | "event" |

**Return:** String

----

### MapAvailability()
&emsp;**`MapAvailability(avail, notification, type)`**

| Parameter    | Type   | Default |
|--------------|--------|---------|
| avail        | [Availability][] object | |
| notification | String | None    |
| type         | String | "map"   |

**Return:** String

----

### UnitData()
&emsp;**`UnitData(SRPGMap)`**

| Parameter | Type |
|-----------|------|
| SRPGMap   | [SRPGMap][] object |

**Return:** String

----

### InOtherLanguage()
&emsp;**`InOtherLanguage(ids, mapName, reorder)`**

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

### REFINED_TYPE

**Type:** Dict (Integer, String)

### USE_ALLY_STATS

**Type:** List (String)

### USE_ENEMY_STATS

**Type:** List (String)

### allLanguages

**Type:** Dict (String, [Language](#Language-object) object)

#### Language object

```jsonnet
{
    "USEN": String,
    "JPJA": String,
    "EUDE": String,
    "EUES": String,
    "USES": String,
    "EUFR": String,
    "EUIT": String,
    "TWZH": String,
    "USPT": String,
}
```

## Internal functions

### needBackdrop()
&emsp;**`needBackdrop(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** Boolean

----

### containDebris()
&emsp;**`containDebris(terrain)`**

| Parameter | Type                  |
|-----------|-----------------------|
| terrain   | List (List (Integer)) |

**Return:** Boolean

----

### mapTerrain()
&emsp;**`mapTerrain(terrain, wallStyle, x, y, useDebris)`**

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
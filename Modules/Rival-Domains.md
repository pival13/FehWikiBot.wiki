[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/RD.py) use to create [Rival Domains](https://feheroes.fandom.com/wiki/Rival_Domains) pages.

[[_TOC_]]

## Functions

### RivalDomains()
&emsp;**`RivalDomains(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

## \_\_main\_\_

```bash
python3 RD.py [mapId]...
```

## Internal functions

### getDuplicateMap()
&emsp;**`getDuplicateMap(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### drawRDMapLayout()
&emsp;**`drawRDMapLayout(mapLayout)`**

| Parameter | Type               |
|-----------|--------------------|
| mapLayout | Object (see below) |

**Return:** String

----

### RDMapLayout()
&emsp;**`RDMapLayout(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### RDMapInfobox()
&emsp;**`RDMapInfobox(StageEvent)`**

| Parameter  | Type   |
|------------|--------|
| StageEvent | [StageEvent][] object |

**Return:** String

----

[StageEvent]: /Reverse/Modules/RevMap#
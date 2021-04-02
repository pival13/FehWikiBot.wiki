[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/StoryParalogue.py) use to create [Story](https://feheroes.fandom.com/wiki/Story_Maps) and [Paralogue](https://feheroes.fandom.com/wiki/Paralogues) map pages.

[[_TOC_]]

## Functions

### StoryMap()
&emsp;**`StoryMap(mapId, StageScenario, index, notif)`**

| Parameter     | Type                     | Default |
|---------------|--------------------------|---------|
| mapId         | String                   |         |
| StageScenario | [StageScenario][] object | None    |
| index         | Integer                  | None    |
| notif         | String                   | ""      |

**Return:** String

----

### ParalogueMap()
&emsp;**`ParalogueMap(mapId, StageScenario, index, notif)`**

| Parameter     | Type                     | Default |
|---------------|--------------------------|---------|
| mapId         | String                   |         |
| StageScenario | [StageScenario][] object | None    |
| index         | Integer                  | None    |
| notif         | String                   | ""      |

**Return:** String

----

### StoryGroup()
&emsp;**`StoryGroup(groupId)`**

| Parameter | Type   |
|-----------|--------|
| groupId   | String |

**Return:** Dict (String, String)

----

### ParalogueGroup()
&emsp;**`ParalogueGroup(groupId)`**

| Parameter | Type   |
|-----------|--------|
| groupId   | String |

**Return:** Dict (String, String)

----


## \_\_main\_\_

```bash
python3 StoryParalogue.py [mapId | groupId]...
```

## Internal functions

### StoryMapInfobox()
&emsp;**`StoryMapInfobox(stage, field, mapId, index)`**

| Parameter | Type                     |
|-----------|--------------------------|
| stage     | [StageScenario][] object |
| field     | [SRPGMap.field][] object |
| mapId     | String                   |
| index     | Integer                  |

**Return:** String

----

### StoryUnitData()
&emsp;**`StoryUnitData(SRPGMap, StageEvent, index)`**

| Parameter  | Type                     |
|------------|--------------------------|
| SRPGMap    | [SRPGMap][] object       |
| StageEvent | [StageScenario][] object |
| index      | Integer                  |

**Return:** String

----

[StageScenario]: /Reverse/Modules/RevMap#
[SRPGMap]: /Reverse/Modules/RevMap#
[SRPGMap.field]: /Reverse/Modules/RevMap#
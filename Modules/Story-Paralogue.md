A module use to create [Story](https://feheroes.fandom.com/wiki/Story_Maps) and [Paralogue](https://feheroes.fandom.com/wiki/Paralogues) map pages.

[[_TOC_]]

## Functions

### StoryMap(mapId, StageScenario, index, notif)

| Parameter     | Type    | Default |
|---------------|---------|---------|
| mapId         | String  |         |
| StageScenario | [StageScenario](/Reverse/Modules/RevMap#) object | None |
| index         | Integer | None    |
| notif         | String  | ""      |

**Return:** String

----

### ParalogueMap(mapId, StageScenario, index, notif)

| Parameter     | Type    | Default |
|---------------|---------|---------|
| mapId         | String  |         |
| StageScenario | [StageScenario](/Reverse/Modules/RevMap#) object | None |
| index         | Integer | None    |
| notif         | String  | ""      |

**Return:** String

----

### StoryGroup(groupId)

| Parameter | Type   |
|-----------|--------|
| groupId   | String |

**Return:** Dict (String, String)

----

### ParalogueGroup(groupId)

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

### StoryMapInfobox(stage, field, mapId, index)

| Parameter | Type    |
|-----------|---------|
| stage     | [StageScenario](/Reverse/Modules/RevMap#) object |
| field     | [SRPGMap.field](/Reverse/Modules/RevMap#) object |
| mapId     | String  |
| index     | Integer |

**Return:** String

----

### StoryUnitData(SRPGMap, StageEvent, index)

| Parameter  | Type    |
|------------|---------|
| SRPGMap    | [SRPGMap](/Reverse/Modules/RevMap#) object |
| StageEvent | [StageScenario](/Reverse/Modules/RevMap#) object |
| index      | Integer |

**Return:** String

----


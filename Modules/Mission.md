

[[_TOC_]]

## Functions

### Mission(minTime, maxTime)

| Parameter | Type   |
|-----------|--------|
| minTime   | String |
| maxTime   | String |

**Return:** String

----

### MissionsOf(update: str)

| Parameter | Type   |
|-----------|--------|
| update    | String |

**Return:** String

----


## \_\_main\_\_

```bash
python3 Mission.py [start [end]]
```

## Internal globals

| Name            | Type | Descripton |
|-----------------|------|------------|
| SORTING_PATTERN | List (`{"value": Integer, "pattern": String, ("nbQuests": Integer)}`)

## Internal functions
### groupQuestJsonToStr(groups: list)

| Parameter | Type |
|-----------|------|
| groups    | List ([Group quest object](/Reverse/Modules/RevQuest#)) |

**Return:** String

----

### parseSortValue(quests: dict)

| Parameter | Type   |
|-----------|--------|
| quests    | [Group quest object](/Reverse/Modules/RevQuest#) |

**Return:** Integer

----

### parseStage(quest: dict, startTime: str)

| Parameter | Type   |
|-----------|--------|
| quest     | [Quest object](/Reverse/Modules/RevQuest#) |
| startTime | String |

**Return:** String

----

### parseQuests(questDiffs: dict, startTime: str)

| Parameter  | Type   |
|------------|--------|
| questDiffs | `difficulties` field of [Group quest object](/Reverse/Modules/RevQuest#)
| startTime  | String |

**Return:** List ([Wiki's quest object](https://feheroes.fandom.com/wiki/Module:Quest) as String)

----

### parseQuestGroup(missions: list)

| Parameter | Type |
|-----------|------|
| missions  | List ([Group quest object](/Reverse/Modules/RevQuest#)) |

**Return:** List ([Wiki's group quest object](https://feheroes.fandom.com/wiki/Module:Quest))

----



[[_TOC_]]

## Functions

### Mission(minTime, maxTime)

| Parameter | Type   |
|-----------|--------|
| minTime   | String |
| maxTime   | String |

**Return:** String

----

### MissionsOf(update)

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
### groupQuestJsonToStr(groups)

| Parameter | Type |
|-----------|------|
| groups    | List ([Group quest](/Reverse/Modules/RevQuest#) object) |

**Return:** String

----

### parseSortValue(quests)

| Parameter | Type   |
|-----------|--------|
| quests    | [Group quest](/Reverse/Modules/RevQuest#) object |

**Return:** Integer

----

### parseStage(quest, startTime)

| Parameter | Type   |
|-----------|--------|
| quest     | [Quest](/Reverse/Modules/RevQuest#) object |
| startTime | String |

**Return:** String

----

### parseQuests(questDiffs, startTime)

| Parameter  | Type   |
|------------|--------|
| questDiffs | `difficulties` field of [Group quest](/Reverse/Modules/RevQuest#) object
| startTime  | String |

**Return:** List ([Wiki's quest](https://feheroes.fandom.com/wiki/Module:Quest) object as String)

----

### parseQuestGroup(missions)

| Parameter | Type |
|-----------|------|
| missions  | List ([Group quest](/Reverse/Modules/RevQuest#) object) |

**Return:** List ([Wiki's group quest](https://feheroes.fandom.com/wiki/Module:Quest) object)

----

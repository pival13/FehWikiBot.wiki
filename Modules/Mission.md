[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/Mission.py) use to create quests objects, usable with [Module:Quests](https://feheroes.fandom.com/wiki/Module:Quest).

[[_TOC_]]

## Functions

### Mission()
&emsp;**`Mission(minTime, maxTime)`**

| Parameter | Type   |
|-----------|--------|
| minTime   | String |
| maxTime   | String |

**Return:** String

----

### MissionsOf()
&emsp;**`MissionsOf(update)`**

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

### SORTING_PATTERN

**Type:** List (below object)
```jsonnet
{
    "value": Integer,
    "pattern": String,
    "nbQuests": Integer (Optional)
}
```

## Internal functions
### groupQuestJsonToStr()
&emsp;**`groupQuestJsonToStr(groups)`**

| Parameter | Type |
|-----------|------|
| groups    | List ([Group quest][] object) |

**Return:** String

----

### parseSortValue()
&emsp;**`parseSortValue(quests)`**

| Parameter | Type   |
|-----------|--------|
| quests    | [Group quest][] object |

**Return:** Integer

----

### parseStage()
&emsp;**`parseStage(quest, startTime)`**

| Parameter | Type   |
|-----------|--------|
| quest     | [Quest][] object |
| startTime | String |

**Return:** String

----

### parseQuests()
&emsp;**`parseQuests(questDiffs, startTime)`**

| Parameter  | Type   |
|------------|--------|
| questDiffs | `difficulties` field of [Group quest][] object
| startTime  | String |

**Return:** List ([Wiki's quest](https://feheroes.fandom.com/wiki/Module:Quest) object as String)

----

### parseQuestGroup()
&emsp;**`parseQuestGroup(missions)`**

| Parameter | Type |
|-----------|------|
| missions  | List ([Group quest][] object) |

**Return:** List ([Wiki's group quest](https://feheroes.fandom.com/wiki/Module:Quest) object)

----

[Quest]: /Reverse/Modules/RevQuest#
[Group quest]: /Reverse/Modules/RevQuest#
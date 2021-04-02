[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/HB.py) use to create [Grand](https://feheroes.fandom.com/wiki/Grand_Hero_Battle_maps), [Bound](https://feheroes.fandom.com/wiki/Bound_Hero_Battle_maps), [Legendary](https://feheroes.fandom.com/wiki/Legendary_Hero_Battle_maps) and [Mythic](https://feheroes.fandom.com/wiki/Mythic_Hero_Battle_maps) Hero Battle map pages. Can be use to add a new revival or a [Limited](https://feheroes.fandom.com/wiki/Limited_Hero_Battle_maps) version as well.

[[_TOC_]]

## Functions

### GrandHeroBattle()
&emsp;**`GrandHeroBattle(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### BoundHeroBattle()
&emsp;**`BoundHeroBattle(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** Dict (String, String)

----

### LegendaryHeroBattle()
&emsp;**`LegendaryHeroBattle(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### LimitedHeroBattle()
&emsp;**`LimitedHeroBattle(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** Dict (String, String)

----

### RevivalHeroBattle()
&emsp;**`RevivalHeroBattle(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** Dict (String, String)

----


## \_\_main\_\_

```bash
python3 HB.py [mapId]...
```

## Internal functions

### getHeroWithName()
&emsp;**`getHeroWithName(name)`**

| Parameter | Type   |
|-----------|--------|
| name      | String |

**Return:** [Person][] object

----

### getBHBHero()
&emsp;**`getBHBHero(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** List (String)

----

### HBMapInfobox()
&emsp;**`HBMapInfobox(StageEvent, group, SRPGMap)`**

| Parameter  | Type   | Default |
|------------|--------|---------|
| StageEvent | [StageEvent][] object | |
| group      | String |         |
| SRPGMap    | [SRPGMap][] object | None |

**Return:** String

----

### HBUnitData()
&emsp;**`HBUnitData(StageEvent, SRPGMap, hero)`**

| Parameter  | Type   |
|------------|--------|
| StageEvent | [StageEvent][] object |
| SRPGMap    | [SRPGMap][] object |
| hero       | [Person][] object / List (Person object)

**Return:** String

----

### LimitedHeroBattleTemplate()
&emsp;**`LimitedHeroBattleTemplate(StageEvent)`**

| Parameter  | Type |
|------------|------|
| StageEvent | [StageEvent][] object |

**Return:** String

[Person]: /Reverse/Modules/RevUnit#
[StageEvent]: /Reverse/Modules/RevMap#
[SRPGMap]: /Reverse/Modules/RevMap#
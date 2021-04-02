[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/DerivedMap.py) use to create [Squad Assault](https://feheroes.fandom.com/wiki/Squad_Assault) and [Chain Challenge](https://feheroes.fandom.com/wiki/Chain_Challenge) pages.

[[_TOC_]]

## Functions

### SquadAssault()
&emsp;**`SquadAssault(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### ChainChallengeMap()
&emsp;**`ChainChallengeMap(mapId, StageEvent, index, notif)`**

| Parameter  | Type    | Default |
|------------|---------|---------|
| mapId      | String  |         |
| StageEvent | [SequentialTrialStory][] object | None |
| index      | Integer | None    |
| notif      | String  | ""      |

**Return:** String

----

### ChainChallengeGroup()
&emsp;**`ChainChallengeGroup(groupId)`**

| Parameter | Type   |
|-----------|--------|
| groupId   | String |

**Return:** Dict (String, String)

----

### BlessedGarden()
&emsp;**`BlessedGarden(groupId)`**

**Currently inexistant**


## \_\_main\_\_

```bash
python3 DerivedMap.py [mapId | groupId]
```

## Internal functions

### MapIdToDiff()
&emsp;**`MapIdToDiff(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### getRequiredStage()
&emsp;**`getRequiredStage(mapId)`**

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** [StageScenario][] object

----

### BasedCC()
&emsp;**`BasedCC(StageEvent, index)`**

| Parameter  | Type    |
|------------|---------|
| StageEvent | [SequentialTrialStory][] object (`Main` or `Side` independently) |
| index      | Integer |

**Return:** 

----

### getDerivedSettings()
&emsp;**`getDerivedSettings(dMap, groupId, index)`**

| Parameter | Type    |
|-----------|---------|
| dMap      | List ([DerivedMap][] object) |
| groupId   | String  |
| index     | Integer |

**Return:** [DerivedSettings.value][] object

----

### MapInfoboxCC()
&emsp;**`MapInfoboxCC(stage, index)`**

| Parameter | Type    |
|-----------|---------|
| stage     | [SequentialTrialStory][] object |
| index     | Integer |

**Return:** 

----

### DerivedUnitData()
&emsp;**`DerivedUnitData(derivedMap, i, newId)`**

| Parameter  | Type    |
|------------|---------|
| derivedMap | List ([DerivedMap][] object) |
| i          | Integer |
| newId      | String  |

**Return:** String

----

### UnitDataSA()
&emsp;**`UnitDataSA(maps)`**

| Parameter | Type   |
|-----------|--------|
| maps      | [SquentialTrialBind.scenario.maps][] object |

**Return:** String

----

### UnitDataCC()
&emsp;**`UnitDataCC(stage, index)`**

| Parameter | Type    |
|-----------|---------|
| stage     | [SequentialTrialStory][] object
| index     | Integer |

**Return:** String

## DerivedMapSettings.py

[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/DerivedMapSettings.py) which simply holds globals used by `DerivedMap.py`.

### DERIVED_SETTINGS

**Type:** List ([DerivedSettings](#DerivedSettings-object) object)

#### `DerivedSettings` object

```jsonnet
{
    "value": List ({
        "name": String,
        "diff": List (String),
        "extraCond": (String, Integer) -> Boolean,
    }),
    "mapCond": List (DerivedMap object),
}
```
>[DerivedMap][] object

### REORGANIZED_DERIVED_SETTINGS

**Type:** List ([DerivedSettings](#DerivedSettings-object) object)

[StageScenario]: /Reverse/Modules/RevMap#
[SequentialTrialStory]: https://github.com/HertzDevil/feh-assets-json/tree/book5/files/assets/Common/SRPG/SequentialTrialMainStory
[DerivedMap]: https://github.com/HertzDevil/feh-assets-json/blob/book5/files/assets/Common/SRPG/SequentialTrialMainStory/00_first.json#L27
[SquentialTrialBind.scenario.maps]: https://github.com/HertzDevil/feh-assets-json/blob/book5/files/assets/Common/SRPG/SequentialTrialBind/00_first.json#L19
[DerivedSettings.value]: #DerivedSettings-object
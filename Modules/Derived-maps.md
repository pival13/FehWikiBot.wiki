A module use to create [Squad Assault](https://feheroes.fandom.com/wiki/Squad_Assault) and [Chain Challenge](https://feheroes.fandom.com/wiki/Chain_Challenge) pages.

[[_TOC_]]

## Functions

### SquadAssault(mapId)

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### ChainChallengeMap(mapId, StageEvent, index, notif)

| Parameter  | Type    | Default |
|------------|---------|---------|
| mapId      | String  |         |
| StageEvent | [SequentialTrialStory](https://github.com/HertzDevil/feh-assets-json/tree/book5/files/assets/Common/SRPG/SequentialTrialMainStory) object | None |
| index      | Integer | None    |
| notif      | String  | ""      |

**Return:** String

----

### ChainChallengeGroup(groupId)

| Parameter | Type   |
|-----------|--------|
| groupId   | String |

**Return:** Dict (String, String)

----

### BlessedGarden(groupId)

**Currently inexistant**


## \_\_main\_\_

```bash
python3 DerivedMap.py [mapId | groupId]
```

## Internal functions

### MapIdToDiff(mapId)

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

### getRequiredStage(mapId)

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** [StageScenario](/Reverse/Modules/RevMap#) object

----

### BasedCC(StageEvent, index)

| Parameter  | Type    |
|------------|---------|
| StageEvent | [SequentialTrialStory](https://github.com/HertzDevil/feh-assets-json/tree/book5/files/assets/Common/SRPG/SequentialTrialMainStory) object |
| index      | Integer |

**Return:** 

----

### getDerivedSettings(dMap, groupId, index)

| Parameter | Type    |
|-----------|---------|
| dMap      | List ([DerivedMap](https://github.com/HertzDevil/feh-assets-json/blob/book5/files/assets/Common/SRPG/SequentialTrialMainStory/00_first.json#L27) object) |
| groupId   | String  |
| index     | Integer |

**Return:** [DERIVED_SETTINGS.value](/Tools-modules#derived_settings) object

----

### MapInfoboxCC(stage, index)

| Parameter | Type    |
|-----------|---------|
| stage     | [SequentialTrialStory](https://github.com/HertzDevil/feh-assets-json/tree/book5/files/assets/Common/SRPG/SequentialTrialMainStory) object |
| index     | Integer |

**Return:** 

----

### DerivedUnitData(derivedMap, i, newId)

| Parameter  | Type    |
|------------|---------|
| derivedMap | List ([DerivedMap](https://github.com/HertzDevil/feh-assets-json/blob/book5/files/assets/Common/SRPG/SequentialTrialMainStory/00_first.json#L27) object) |
| i          | Integer |
| newId      | String  |

**Return:** String

----

### UnitDataSA(maps)

| Parameter | Type   |
|-----------|--------|
| maps      | [SquentialTrialBind.scenario.maps](https://github.com/HertzDevil/feh-assets-json/blob/book5/files/assets/Common/SRPG/SequentialTrialBind/00_first.json#L19) object |

**Return:** String

----

### UnitDataCC(stage, index)

| Parameter | Type    |
|-----------|---------|
| stage     | [SequentialTrialStory](https://github.com/HertzDevil/feh-assets-json/tree/book5/files/assets/Common/SRPG/SequentialTrialMainStory) object
| index     | Integer |

**Return:** String

A module used to create element related to story.

[[_TOC_]]

## Globals

| Name       | Type | Description |
|------------|------|-------------|
| UNIT_IMAGE | Dict (String, [Person](/Reverse/Module/RevUnit#)/[Enemy](/Reverse/Module/RevUnit#) object) |  |

## Functions

### Conversation(mapId, tag)

| Parameter | Type   |
|-----------|--------|
| mapId     | String |
| tag       | String |

**Return:** String

----

### StoryNavBar(mapId, prev, next)

| Parameter | Type   | Default |
|-----------|--------|---------|
| mapId     | String |         |
| prev      | String | ""      |
| next      | String | ""      |

**Return:** String

----

### Story(mapId)

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

## \_\_main\_\_

```bash
python3 scenario.py mapId
```

## Internal functions

### parseScenario(s, lang)

| Parameter | Type   |
|-----------|--------|
| s         | String |
| lang      | String |

**Return:** List (String)

----

### parseStructure(obj, lang)

| Parameter | Type   |
|-----------|--------|
| obj       | [Message](/Reverse/Modules/RevData#) object |
| lang      | String |

**Return:** List (String)

----

A module whose goal is to create redirect from page on the Wiki.

[[_TOC_]]

## Globals

| Name           | Type | Description |
|----------------|------|-------------|
| SKILL_DATA     | List ([Skill](/Reverse/Modules/#) object) |             |
| ACCESSORY_DATA | Dict (String, [Accessory](/Reverse/Modules/#) object) |             |

## Functions

### redirect(name, redirect)

| Parameter | Type   |
|-----------|--------|
| name      | String |
| redirect  | String |

**Return:** —

----

### main(start)

| Parameter | Type   | Default |
|-----------|--------|---------|
| start     | String | None    |

**Return:** —

----


## \_\_main\_\_

```bash
python3 redirect.py [time]
```

## Internal functions

### getWeaponName(sprite)

| Parameter | Type   |
|-----------|--------|
| sprite    | String |

**Return:** String

----

### getAccessoryName(sprite)

| Parameter | Type   |
|-----------|--------|
| sprite    | String |

**Return:** String

----

A module whose goal is to create redirect from page on the Wiki.

[[_TOC_]]

## Globals

| Name           | Type | Description |
|----------------|------|-------------|
| SKILL_DATA     | List ([Skill object](/Reverse/Modules/#)) |             |
| ACCESSORY_DATA | Dict (String, [Accessory object](/Reverse/Modules/#)) |             |

## Functions

### redirect(name: str, redirect: str)

| Parameter | Type   |
|-----------|--------|
| name      | String |
| redirect  | String |

**Return:** —

### main(start=None)

| Parameter | Type   | Default |
|-----------|--------|---------|
| start     | String | None    |

**Return:** —


## \_\_main\_\_

```bash
python3 redirect.py [time]
```

## Internal functions

### getWeaponName(sprite: str)

| Parameter | Type   |
|-----------|--------|
| sprite    | String |

**Return:** String

### getAccessoryName(sprite: str)

| Parameter | Type   |
|-----------|--------|
| sprite    | String |

**Return:** String

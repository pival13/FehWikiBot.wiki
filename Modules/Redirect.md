[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/redirect.py) whose goal is to create redirect from page on the Wiki.

[[_TOC_]]

## Globals

### SKILL_DATA

**Type:** List ([Skill][] object)

### ACCESSORY_DATA

**Type:** Dict (String, [Accessory][] object)

## Functions

### redirect()
&emsp;**`redirect(name, redirect)`**

| Parameter | Type   |
|-----------|--------|
| name      | String |
| redirect  | String |

**Return:** —

----

### main()
&emsp;**`main(start)`**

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

### getWeaponName()
&emsp;**`getWeaponName(sprite)`**

| Parameter | Type   |
|-----------|--------|
| sprite    | String |

**Return:** String

----

### getAccessoryName()
&emsp;**`getAccessoryName(sprite)`**

| Parameter | Type   |
|-----------|--------|
| sprite    | String |

**Return:** String

----

[Skill]: /Reverse/Modules/#
[Accessory]: /Reverse/Modules/#
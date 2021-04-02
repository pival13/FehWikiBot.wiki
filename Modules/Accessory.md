[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/Accessory.py) use to create [Accessory](https://feheroes.fandom.com/wiki/Accessories) pages.

[[_TOC_]]

## Functions

### Accessory()
&emsp;**`Accessory(sprite)`**

| Parameter | Type   |
|-----------|--------|
| sprite    | String |

**Return** String

----

### AccessoryOf()
&emsp;**`AccessoryOf(tag_update)`**

| Parameter  | Type   |
|------------|--------|
| tag_update | String |

**Return:** Dict (String, String)

----

## \_\_main\_\_

```bash
python3 Accessory.py [tag_update | sprite_name]...
```

## Internal globals

### ACCESSORY_TYPE

**Type:** List (String)

## Internal functions

### AccessoryInfobox()
&emsp;**`AccessoryInfobox(data)`**

| Parameter | Type                 |
|-----------|----------------------|
| data      | [Accessory][] object |

**Return:** String

----

### AccessoryObtention()
&emsp;**`AccessoryObtention(tagid)`**

| Parameter | Type   |
|-----------|--------|
| tagid     | String |

**Return:** String

----

[Accessory]: https://github.com/HertzDevil/feh-assets-json/blob/book5/files/assets/Common/DressAccessory/Data/41_muspell01.json#L2
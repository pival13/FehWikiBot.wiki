[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/Accessory.py) use to create [Accessory](https://feheroes.fandom.com/wiki/Accessories) pages.

[[_TOC_]]

## Functions

### Accessory(sprite)

| Parameter | Type   |
|-----------|--------|
| sprite    | String |

**Return:** String

----

### AccessoryOf(tag_update)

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

| Name           | Type          | Description |
|----------------|---------------|-------------|
| ACCESSORY_TYPE | List (String) |

## Internal functions

### AccessoryInfobox(data)

| Parameter | Type                 |
|-----------|----------------------|
| data      | [Accessory][] object |

**Return:** String

----

### AccessoryObtention(tagid)

| Parameter | Type   |
|-----------|--------|
| tagid     | String |

**Return:** String

----

[Accessory]: https://github.com/HertzDevil/feh-assets-json/blob/book5/files/assets/Common/DressAccessory/Data/41_muspell01.json#L2
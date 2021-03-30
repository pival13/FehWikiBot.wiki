[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/HoF.py) use to create [Hall of Forms](https://feheroes.fandom.com/wiki/Hall_of_Forms) event pages.

[[_TOC_]]

## Functions

### HallOfForms(tag)

| Parameter | Type   |
|-----------|--------|
| tag       | String |

**Return:** Dict (String, String)

----

## \_\_main\_\_

```bash
python3 HoF.py [update_tag]...
```

## Internal Function

### HoFInfobox(data, nb)

| Parameter | Type                 |
|-----------|----------------------|
| data      | [IdolTower][] object |
| nb        | Integer              |

**Return:** String

----

### HoFRewards(data)

| Parameter | Type                 |
|-----------|----------------------|
| data      | [IdolTower][] object |

**Return:** String

----

[IdolTower]: /Reverse/Modules/RevHoF#
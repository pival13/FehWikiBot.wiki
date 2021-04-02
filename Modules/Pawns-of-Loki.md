[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/PoL.py) use to create [Pawns of Loki](https://feheroes.fandom.com/wiki/Pawns_of_Loki) event pages.

[[_TOC_]]

## Globals

### WEAPON_CATEGORY

**Type:** Dict (Integer, String)

## Functions

### PawnsOfLoki()
&emsp;**`PawnsOfLoki(tag)`**

| Parameter | Type   |
|-----------|--------|
| tag       | String |

**Return:** Dict (String, String)

----

## \_\_main\_\_

```bash
python3 PoL.py [update_tag]...
```

## Internal Function

### PoLInfobox()
&emsp;**`PoLInfobox(data)`**

| Parameter | Type                 |
|-----------|----------------------|
| data      | [BoardGame][] object |

**Return:** String

----

### PoLAvailability()
&emsp;**`PoLAvailability(data)`**

| Parameter | Type                 |
|-----------|----------------------|
| data      | [BoardGame][] object |

**Return:** String

----

### PoLRewards()
&emsp;**`PoLRewards(data)`**

| Parameter | Type                 |
|-----------|----------------------|
| data      | [BoardGame][] object |

**Return:** String

----

[BoardGame]: /Reverse/Modules/RevPoL#
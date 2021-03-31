[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/HO.py) use to create [Heroic Ordeals](https://feheroes.fandom.com/wiki/Heroic_Ordeals) pages.

[[_TOC_]]

## Functions

### HeroicOrdeals(mapId)

| Parameter | Type   |
|-----------|--------|
| mapId     | String |

**Return:** String

----

## \_\_main\_\_

```bash
python3 HO.py [mapId]...
```

## Internal globals

| Name       | Type                 | Description |
|------------|----------------------|-------------|
| SERIES_BGM | List (List (String)) |  |

## Internal functions

### getHeroJson(heroId)

| Parameter | Type    |
|-----------|---------|
| heroId    | Integer |

**Return:** [Person](/Reverse/Modules/RevUnit#) object
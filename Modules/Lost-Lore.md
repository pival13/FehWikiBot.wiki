[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/LL.py) use to create [Lost Lore](https://feheroes.fandom.com/wiki/Lost_Lore) event pages.

[[_TOC_]]

## Functions

### LostLore(tag)

| Parameter | Type   |
|-----------|--------|
| tag       | String |

**Return:** Dict (String, String)

----

## \_\_main\_\_

```bash
python3 LL.py [update_tag]...
```

## Internal globals

| Name       | Type           | Description |
|------------|----------------|-------------|
| extraTeams | List (Integer) | **This will eventually disappear** |

## Internal function

### LLInfobox(data, strikes)

| Parameter | Type                               |
|-----------|------------------------------------|
| data      | [Trip][] object                    |
| strikes   | List ([Trip.maps.strike][] object) |

**Return:** String

----

### LLRewards(data)

| Parameter | Type            |
|-----------|-----------------|
| data      | [Trip][] object |

**Return:** String

----

### LLSaga(data, tag)

| Parameter | Type            |
|-----------|-----------------|
| data      | [Trip][] object |
| tag       | String          |

**Return:** String

----

### LLLocation(data)

| Parameter | Type            |
|-----------|-----------------|
| data      | [Trip][] object |

**Return:** String

----

### LLUnit(data, strikes)

| Parameter | Type                               |
|-----------|------------------------------------|
| data      | [Trip][] object                    |
| strikes   | List ([Trip.maps.strike][] object) |

**Return:** String

----

[Trip]: /Reverse/Modules/RevLL#
[Trip.maps.strike]: /Reverse/Modules/RevLL#
[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/LL.py) use to create [Lost Lore](https://feheroes.fandom.com/wiki/Lost_Lore) event pages.

[[_TOC_]]

## Functions

### LostLore()
&emsp;**`LostLore(tag)`**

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

### extraTeams

**Type:** List (Integer)

**This will eventually disappear**

## Internal function

### LLInfobox()
&emsp;**`LLInfobox(data, strikes)`**

| Parameter | Type                               |
|-----------|------------------------------------|
| data      | [Trip][] object                    |
| strikes   | List ([Trip.maps.strike][] object) |

**Return:** String

----

### LLRewards()
&emsp;**`LLRewards(data)`**

| Parameter | Type            |
|-----------|-----------------|
| data      | [Trip][] object |

**Return:** String

----

### LLSaga()
&emsp;**`LLSaga(data, tag)`**

| Parameter | Type            |
|-----------|-----------------|
| data      | [Trip][] object |
| tag       | String          |

**Return:** String

----

### LLLocation()
&emsp;**`LLLocation(data)`**

| Parameter | Type            |
|-----------|-----------------|
| data      | [Trip][] object |

**Return:** String

----

### LLUnit()
&emsp;**`LLUnit(data, strikes)`**

| Parameter | Type                               |
|-----------|------------------------------------|
| data      | [Trip][] object                    |
| strikes   | List ([Trip.maps.strike][] object) |

**Return:** String

----

[Trip]: /Reverse/Modules/RevLL#
[Trip.maps.strike]: /Reverse/Modules/RevLL#
[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/RS.py) use to create [Røkkr Sieges](https://feheroes.fandom.com/wiki/Røkkr_Sieges) event pages.

[[_TOC_]]

## Functions

### RokkrSieges()
&emsp;**`Rokkrsieges(tag)`**

| Parameter | Type   |
|-----------|--------|
| tag       | String |

**Return:** Dict (String, String)

----

## \_\_main\_\_

```bash
python3 RS.py [update_tag]...
```

## Internal function

### RSInfobox()
&emsp;**`RSInfobox(data, nb)`**

| Parameter | Type               |
|-----------|--------------------|
| data      | [Shadows][] object |
| nb        | Integer            |

**Return:** String

### RSAvailability()
&emsp;**`RSAvailability(data)`**

| Parameter | Type               |
|-----------|--------------------|
| data      | [Shadows][] object |

**Return:** String

----

### RSRewards()
&emsp;**`RSRewards(data)`**

| Parameter | Type            |
|-----------|-----------------|
| data      | [Shadows][] object |

**Return:** String

----

### RSUnits()
&emsp;**`RSUnits(data)`**

| Parameter | Type               |
|-----------|--------------------|
| data      | [Shadows][] object |

**Return:** String

----

[Shadows]: /Reverse/Modules/RevRS#
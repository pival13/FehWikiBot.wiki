[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/MS.py) use to create [Mjölnir's Strike](https://feheroes.fandom.com/wiki/Mjölnir%27s_Strike) event pages.

[[_TOC_]]

## Functions

### MjolnirsStrike()
&emsp;**`MjolnirsStrike(tag)`**

| Parameter | Type   |
|-----------|--------|
| tag       | String |

**Return:** Dict (String, String)

----

## \_\_main\_\_

```bash
python3 MS.py 
```

### MSResult.py

[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/MSResult.py) use to update result on existing Mjölnir's Strike pages.

```bash
python3 MSResult.py [MS_number]...
```

## Internal Function

### MSInfobox()
&emsp;**`MSInfobox(data, nb)`**

| Parameter | Type               |
|-----------|--------------------|
| data      | [Mjolnir][] object |
| nb        | Integer            |

**Return:** String

----

### MSAvailability()
&emsp;**`MSAvailability(data, nb, isStart)`**

| Parameter | Type               |
|-----------|--------------------|
| data      | [Mjolnir][] object |
| nb        | Integer            |
| isStart   | Boolean           `|

**Return:** String

----

### MSRewards()
&emsp;**`MSRewards(data)`**

| Parameter | Type               |
|-----------|--------------------|
| data      | [Mjolnir][] object |

**Return:** String

----

[Mjolnir]: /Reverse/Modules/RevMS#
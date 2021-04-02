[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/FP.py) use to create [Frontline Phalanx](https://feheroes.fandom.com/wiki/Frontline_Phalanx) event pages.

[[_TOC_]]

## Functions

### FrontlinePhalanx()
&emsp;**`FrontlinePhalanx(tag)`**

| Parameter | Type   |
|-----------|--------|
| tag       | String |

**Return:** Dict (String, String)

----

## \_\_main\_\_

```bash
python3 FP.py [update_tag]...
```

## Internal Function

### FPInfobox()
&emsp;**`FPInfobox(data, nb)`**

| Parameter | Type                 |
|-----------|----------------------|
| dict      | [Encourage][] object |
| nb        | Integer              |

**Return:** String

----

### FPRewards()
&emsp;**`FPRewards(data)`**

| Parameter | Type                 |
|-----------|----------------------|
| dict      | [Encourage][] object |

**Return:** String

----

[Encourage]: /Reverse/Modules/RevFP#
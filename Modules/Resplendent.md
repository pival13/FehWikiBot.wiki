[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/redirect.py) whose goal is to update Hero pages to add informations about their resplendent variation.

[[_TOC_]]

## Functions

### ResplendentHero():
&emsp;**`ResplendentHero(unitId)`**

| Parameter | Type   |
|-----------|--------|
| unitId    | String |

**Return:** Dict (String, String)

----

### ResplendentHeroes():
&emsp;**`ResplendentHeroes(tagId)`**

| Parameter | Type   |
|-----------|--------|
| tagId     | String |

**Return:** Dict (String, String)

----

## \_\_main\_\_

```bash
python3 Resplendent.py [update_tag | unit_id | unit_full_name]...
```

## Internal functions

### addResplendentHeroQuotes():
&emsp;**`addResplendentHeroQuotes(unit)`**

| Parameter | Type |
|-----------|------|
| unit      | [SubscriptionCostume][] object |

**Return:** Dict (String, String)

----

### updateResplendentHeroPage():
&emsp;**`updateResplendentHeroPage(unit)`**

| Parameter | Type |
|-----------|------|
| unit      | [SubscriptionCostume][] object |

**Return:** Dict (String, String)

----

[SubscriptionCostume]: /Reverse/Modules/RevUnit#
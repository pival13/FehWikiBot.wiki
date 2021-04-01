[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/FB.py) use to create [Forging Bonds](https://feheroes.fandom.com/wiki/Forging_Bonds) event pages.

[[_TOC_]]

## Functions

### ForgingBonds(tagId)

| Parameter | Type   |
|-----------|--------|
| tagId     | String |

**Return:** Dict (String, String)

----

### exportForgingBonds(tagId)

| Parameter | Type   |
|-----------|--------|
| tagId     | String |

**Return:** —

----

## \_\_main\_\_

```bash
python3 FB.py [tag_update]...
```

## Internal globals

### FB_COLOR

**Type:** List (String)

## Internal Function

### FBInfobox(data)

| Parameter | Type                |
|-----------|---------------------|
| data      | [Portrait][] object |

**Return:** String

----

### FBRewards(data)

| Parameter | Type                |
|-----------|---------------------|
| data      | [Portrait][] object |

**Return:** String

----

### FBConversation(data)

| Parameter | Type                |
|-----------|---------------------|
| data      | [Portrait][] object |

**Return:** String

----

### ForgingBondsOriginal(data)

| Parameter | Type                |
|-----------|---------------------|
| data      | [Portrait][] object |

**Return:** (String, String)

----

### ForgingBondsRevival(data)

| Parameter | Type                |
|-----------|---------------------|
| data      | [Portrait][] object |

**Return:** (String, String)

----

[Portrait]: /Reverse/Modules/RevFB#
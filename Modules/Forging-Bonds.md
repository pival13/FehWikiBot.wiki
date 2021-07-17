[A module](https://github.com/pival13/FehWikiBot/blob/master/FB.py) use to create [Forging Bonds](https://feheroes.fandom.com/wiki/Forging_Bonds) event pages.

## Functions

### ForgingBonds()
&emsp;**`ForgingBonds(tagId)`**

| Parameter | Type   |
|-----------|--------|
| tagId     | String |

**Return:** Dict (String, String)

----

### exportForgingBonds()
&emsp;**`exportForgingBonds(tagId)`**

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

### FBInfobox()
&emsp;**`FBInfobox(data)`**

| Parameter | Type                |
|-----------|---------------------|
| data      | [Portrait][] object |

**Return:** String

----

### FBRewards()
&emsp;**`FBRewards(data)`**

| Parameter | Type                |
|-----------|---------------------|
| data      | [Portrait][] object |

**Return:** String

----

### FBConversation()
&emsp;**`FBConversation(data)`**

| Parameter | Type                |
|-----------|---------------------|
| data      | [Portrait][] object |

**Return:** String

----

### ForgingBondsOriginal()
&emsp;**`ForgingBondsOriginal(data)`**

| Parameter | Type                |
|-----------|---------------------|
| data      | [Portrait][] object |

**Return:** (String, String)

----

### ForgingBondsRevival()
&emsp;**`ForgingBondsRevival(data)`**

| Parameter | Type                |
|-----------|---------------------|
| data      | [Portrait][] object |

**Return:** (String, String)

----

[Portrait]: /Reverse/Modules/RevFB#
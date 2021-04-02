[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/util.py) holding several functions and variables used on most of the other modules.

[[_TOC_]]

## Globals

### DATA

**Type:** Dict (String, String)

A dictionnary holding every string used by the game, except unit's lines and scenarios, in english.

Indexed by their internal tag, which used to begin with `MID_`.

### TODO

**Type:** String

A special string equals to `TODO: `, with specials characters which should display the string on a yellow background on a terminal.

### ERROR

**Type:** String

A special string equals to `ERROR: `, with specials characters which should display the string on a red background on a terminal.

### TIME_FORMAT

**Type:** String

The time format to use on [datetime](https://docs.python.org/3/library/datetime.html)'s methods.

Corresponds to the ISO 8601 format, which is the one used on the wiki.

### MIN_TIME

**Type:** String

The minimum possible datetime ([Epoch](https://en.wikipedia.org/wiki/Epoch_(computing))), on ISO 8601 format.

### MAX_TIME

**Type:** String

The maximum possible datetime that can fit on a signed 32-bit integer ([Epochalypse](https://en.wikipedia.org/wiki/Year_2038_problem)), on ISO 8601 format.

### DIFFICULTIES

**Type:** List (String)

The list of difficulties used on FeH, in increasing difficulties order.

### ROMAN

**Type:** List (String)

A list of roman numbers, from 0 to 10. 0 is set as the empty-string.

### BGMS

**Type:** Dict (String, [BGM][] object)

A dictionnary holding informations about the background musics used on maps.

Indexed by the map tag (usually a letter and four digits).

### SOUNDS

**Type:** Dict (String, [Sound](/Reverse/Modules/RevSound#) object)

A dictionnary holding every sounds used by the game (Background music, sound effect, voice lines).

Indexed by their internal tag.

### URL

**Type:** String

The endpoint of the Fire Emblem Heroes' Wiki's API.

## [PersonalData](/Modules#Personal-data)'s globals

Variables extracted from module `PersonalData`, which are also made accessible here.

### BINLZ_ASSETS_DIR_PATH

**Type:** String

Absolute path to the `assets` directory containing the **unaltered binaries** of the **FeH assets**.

### WEBP_ASSETS_DIR_PATH

**Type:** String

Absolute path to the `assets` directory containing the **original files** of the **FeH assets**. While these files may be named as `.png`, most of them are actually `.webp`.

*Currently unused.*

### JSON_ASSETS_DIR_PATH

**Type:** String

Absolute path to the `assets` directory containing the converted version of the FeH assets into json.

### APK_ASSETS_DIR_PATH

**Type:** String

Absolute path to the `assets` directory containing the **unaltered binaries** of the **FeH Apk**.

*Currently unused.*

### USER

**Type:** String

The name of the user whose hold the bot. It is the name of the user which will be displayed as performing the action.

### BOT

**Type:** String

The name of the bot which will be used to perform action on the wiki.

### PASSWD

**Type:** String

The password of the bot. This is **NOT** the user password, but the password of the bot. See [Special:BotPasswords](https://feheroes.fandom.com/wiki/Special:BotPasswords).

## Functions

### cleanStr()
&emsp;**`cleanStr(string)`**

| Parameter | Type   |
|-----------|--------|
| string    | String |

**Return:** String

----

### timeDiff()
&emsp;**`timeDiff(time, diff)`**

| Parameter | Type    | Default |
|-----------|---------|---------|
| time      | String  |         |
| diff      | Integer | 1       |

**Return:** String

----

### fehBotLogin()
&emsp;**`fehBotLogin()`**

**Return:** [HTTP Session](https://requests.readthedocs.io/en/latest/api/#requests.Session)

An HTTP Session logged to the FeH Wiki's API as a bot.

----

### readFehData()
&emsp;**`readFehData(path, isFull)`**

| Parameter | Type    | Default |
|-----------|---------|---------|
| path      | String  |         |
| isFull    | Boolean | False   |

**Return:** Object (Json)

----

### fetchFehData()
&emsp;**`fetchFehData(path, easySort)`**

| Parameter | Type   | Default  |
|-----------|--------|----------|
| path      | String |          |
| easySort  | String | "id_tag" |

**Return:** List (Object) *OR* Dict (*, Object)

----

### getName()
&emsp;**`getName(id, complete)`**

| Parameter | Type    | Default |
|-----------|---------|---------|
| id        | String  |         |
| complete  | Boolean | True    |

**Return:** String

----

### getBgm()
&emsp;**`getBgm(mapId)`**

| Parameter | Type    |
|-----------|---------|
| mapId     | String  |

**Return:** List (String)

----

### cargoQuery()
&emsp;**`cargoQuery(tables, fields, where, join, group, order, limit)`**

| Parameter | Type            | Default          |
|-----------|-----------------|------------------|
| tables    | String          |                  |
| fields    | String          | "_pageName=Page" |
| where     | String          | "1"              |
| join      | String          | None             |
| group     | String          | None             |
| order     | String          | "_pageID"        |
| limit     | Integer / "max" | "max"            |

**Return:** List (Dict (String, String))

----

### askFor()
&emsp;**`askFor(pattern, intro, ignoreCase)`**

| Parameter  | Type    | Default |
|------------|---------|---------|
| pattern    | String  | None    |
| intro      | String  | None    |
| ignoreCase | Boolean | False   |

**Return:** String *OR* None

----

### askAgreed()
&emsp;**`askAgreed(intro, askYes, askNo, defaultTrue, defaultFalse, useTrueDefault)`**

| Parameter      | Type    | Default |
|----------------|---------|---------|
| intro          | String  |         |
| askYes         | String  | None    |
| askNo          | String  | None    |
| defaultTrue    | *       | None    |
| defaultFalse   | *       | None    |
| useTrueDefault | Boolean | True    |

**Return:** String *OR* *

----

### getToken()
&emsp;**`getToken()`**:

**Return:** String

----

### otherLanguages()
&emsp;**`otherLanguages()`**

**Return:** Dict (String, Dict (String, String))

---

## \_\_main\_\_

```bash
python3 util.py
```

## Internal globals

### SESSION

**Type:** [HTTP Session](https://requests.readthedocs.io/en/latest/api/#requests.Session)

The internal session object return by [`fehBotLogin`](#fehBotLogin()).

Setting this variable at `None` will force ``FehBotLogin` to recreate a new session, which may resolve some errors. Apart from that, do NOT use this variable.

### REMOVE_ACCENT_TABLE

**Type:** Dict (String, String)

Some non-ascii letters with an ascii equivalent, used by [`cleanStr`](#cleanStr(string)).


[BGM]: /Reverse/Modules/RevSound#
[Sound]: /Reverse/Modules/RevSound#
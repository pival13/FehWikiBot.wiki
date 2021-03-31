[A module](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/util.py) holding several functions and variables used on most of the other modules.

[[_TOC_]]

## Globals

| Name         | Type                                                      | Description  |
|--------------|-----------------------------------------------------------|--------------|
| BGMS         | Dict (String, [BGM](/Reverse/Modules/RevSound#) object)   | A dictionnary holding informations about the background musics used on maps.<br>Indexed by the map tag (usually a letter and four digits). |
| DATA         | Dict (String, String)                                     | A dictionnary holding every string used by the game, except unit's lines and scenarios.<br>Indexed by their internal tag, which used to begin with `MID_`. |
| ERROR        | String                                                    | A special string equals to `ERROR: `, with specials characters which should display the string on a red background on a terminal. |
| MAX_TIME     | String                                                    | The maximum possible datetime that can fit on a signed 32-bit integer ([Epochalypse](https://en.wikipedia.org/wiki/Year_2038_problem)), on ISO 8601 format. |
| MIN_TIME     | String                                                    | The minimum possible datetime ([Epoch](https://en.wikipedia.org/wiki/Epoch_(computing))), on ISO 8601 format. |
| DIFFICULTIES | List (String)                                             | The list of difficulties used on FeH, in increasing difficulties order. |
| ROMAN        | List (String)                                             | A list of roman numbers, from 0 to 10. 0 is set as the empty-string. |
| SOUNDS       | Dict (String, [Sound](/Reverse/Modules/RevSound#) object) | A dictionnary holding every sounds used by the game (Background music, sound effect, voice lines).<br>Indexed by their internal tag. |
| TIME_FORMAT  | String                                                    | The time format to use on [datetime](https://docs.python.org/3/library/datetime.html)'s methods.<br>Corresponds to the ISO 8601 format, which is the one used on the wiki. |
| TODO         | String                                                    | A special string equals to `TODO: `, with specials characters which should display the string on a yellow background on a terminal. |
| URL          | String                                                    | The endpoint of the Fire Emblem Heroes' Wiki's API. |

### PersonalData

Variables extracted from module `PersonalData`, which are also made accessible here. More information about it can be found on the [readme](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/README.md#personal-data).

| Name                  | Type   | Description  |
|-----------------------|--------|--------------|
| BINLZ_ASSETS_DIR_PATH | String | Absolute path to the `assets` directory containing the unaltered binaries of the FeH assets. |
| WEBP_ASSETS_DIR_PATH  | String | Absolute path to the `assets` directory containing the original files of the FeH assets. While these files may be named as `.png`, most of them are actually `.webp`. |
| JSON_ASSETS_DIR_PATH  | String | Absolute path to the `assets` directory containing the converted version of the FeH assets into json. |
| APK_ASSETS_DIR_PATH   | String | Absolute path to the `assets` directory containing the unaltered binaries of the FeH Apk. |
| BOT                   | String | The name of the bot. |
| USER                  | String | The name of the user whose hold the bot. |
| PASSWD                | String | The password of the bot. |


## Functions

### cleanStr(string)

| Parameter | Type   |
|-----------|--------|
| string    | String |

**Return:** String

----

### timeDiff(time, diff)

| Parameter | Type    | Default |
|-----------|---------|---------|
| time      | String  |         |
| diff      | Integer | 1       |

**Return:** String

----

### fehBotLogin()

**Return:** [HTTP Session](https://requests.readthedocs.io/en/latest/api/#requests.Session)

An HTTP Session logged to the FeH Wiki's API as a bot.

----

### readFehData(path, isFull)

| Parameter | Type    | Default |
|-----------|---------|---------|
| path      | String  |         |
| isFull    | Boolean | False   |

**Return:** Object (Json)

----

### fetchFehData(path, easySort)

| Parameter | Type   | Default  |
|-----------|--------|----------|
| path      | String |          |
| easySort  | String | "id_tag" |

**Return:** List (Object) *OR* Dict (*, Object)

----

### getName(id, complete)

| Parameter | Type    | Default |
|-----------|---------|---------|
| id        | String  |         |
| complete  | Boolean | True    |

**Return:** String

----

### getBgm(mapId)

| Parameter | Type    |
|-----------|---------|
| mapId     | String  |

**Return:** List (String)

----

### cargoQuery(tables, fields, where, join, group, order, limit)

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

### askFor(pattern, intro, ignoreCase)

| Parameter  | Type    | Default |
|------------|---------|---------|
| pattern    | String  | None    |
| intro      | String  | None    |
| ignoreCase | Boolean | False   |

**Return:** String *OR* None

----

### askAgreed(intro, askYes, askNo, defaultTrue, defaultFalse, useTrueDefault)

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

### getToken():

**Return:** String

----

### otherLanguages()

**Return:** Dict (String, Dict (String, String))

---

## \_\_main\_\_

```bash
python3 util.py
```

## Internal globals

| Name                | Type                  | Description |
|---------------------|-----------------------|-------------|
| SESSION             | [HTTP Session](https://requests.readthedocs.io/en/latest/api/#requests.Session) | The internal session object return by [`fehBotLogin`](#fehBotLogin()). |
| REMOVE_ACCENT_TABLE | Dict (String, String) | Some non-ascii letters and corresponding ascii-letter, used by [`cleanStr`](#cleanStr(string)). |

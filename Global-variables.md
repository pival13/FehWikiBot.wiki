A list of useful global varibales defined throughout files. This includes both user defined and automatically filled variables.

Global variables useful for a single file, such as [Forging Bonds](https://feheroes.fandom.com/wiki/Forging_Bonds)' unit's colors, are not described here, but can be found on their own page's description.

Moreover, globals described here may moved without prior noticed if it has been judged necessary.

[[_TOC_]]

## [`util.py`](/files/Util)
### [`USER`](/files/Util#USER), [`BOT`](/files/Util#BOT), [`PASSWD`](/files/Util#PASSWD)
Three user defined strings which must hold respectively the username of the user who will perform the actions, the name of the bot which will be used and its password.
### [`BINLZ_ASSETS_DIR_PATH`](/files/Util#BINLZ_ASSETS_DIR_PATH), [`WEBP_ASSETS_DIR_PATH`](/files/Util#WEBP_ASSETS_DIR_PATH), [`JSON_ASSETS_DIR_PATH`](/files/Util#JSON_ASSETS_DIR_PATH), [`APK_ASSETS_DIR_PATH`](/files/Util#APK_ASSETS_DIR_PATH)
Four user defined strings which must hold absolute path to the `assets` folder holding respectively source files of the game's assets, original images of the game's assets, jsonified version of the game's assets and source files of the game's APK.
### [`URL`](/files/Util#URL)
A string containing the path to the [FeH Wiki's API](https://feheroes.fandom.com/wiki/Special:ApiSandbox).
### [`TODO`](/files/Util#TODO), [`ERROR`](/files/Util#ERROR)
Two strings containing the string `TODO: ` and `ERROR: `, which shall respectively be displayed on a yellow and red background on a terminal.
### [`ROMAN`](/files/Util#ROMAN)
A list of string representing roman numbers, up to 10.
### [`DIFFICULTIES`](/files/Util#DIFFICULTIES)
A list of string representing the differents FeH difficulties, in ascending order.
### [`TIME_FORMAT`](/files/Util#TIME_FORMAT)
A string containing the format to use for time formatting.
### [`MIN_TIME`](/files/Util#MIN_TIME), [`MAX_TIME`](/files/Util#MAX_TIME)
Two strings containing the minimum time ([epoch](https://en.wikipedia.org/wiki/Epoch_(computing))) and maximum time, formatted with [`TIME_FORMAT`](#time_format)

----
### [`DATA`](/files/Util#DATA)
An automatically defined object, holding for a given message's tag the corresponding string in english.
### [`SOUNDS`](/files/Util#SOUNDS)
An automatically defined object, holding sound object indexed by their tag.
### [`BGMS`](/files/Util#BGMS)
An automatically defined object, holding background music object indexed by map's tag.

## [`mapUtil.py`](/files/Map-Util)
### [`WEAPONS`](/files/Map-Util#WEAPONS)
An automatically defined object, holding weapon object indexed by their tag.
### [`REFINED`](/files/Map-Util#REFINED)
An automatically defined list of refined weapon's tag.

## [`redirect.py`](/files/Redirect)
### [`SKILL_DATA`](/files/Redirect#SKILL_DATA)
An automatically defined object, holding all skill object indexed by their tag. `mapUtil.WEAPONS` is a smaller part of this.
### [`ACCESSORY_DATA`](/files/Redirect#ACCESSORY_DATA)
An automatically defined object, holding all accessories object indexed by their tag.

## [`EventMap.py`](/files/Event-Map)
### [`UNITS`](/files/Event-Map#UNITS)
An automatically defined object, holding all units object indexed by their english full name (name + title).

## [`scenario.py`](/files/Scenario)
### [`UNIT_IMAGE`](/files/Scenario#UNIT_IMAGE)
An automatically defined object, holding all units object indexed by their face name.

## [`reward.py`](/files/Reward)
### [`ITEM_KIND`](/files/Reward#ITEM_KIND), [`AA_ITEM`](/files/Reward#AA_ITEM)
Two lists of strings, holding respectively regular items and [Arena Assault's items](https://feheroes.fandom.com/wiki/Arena_Assault#Items).
### [`COLOR`](/files/Reward#COLOR)
A list of strings, hodling the color use by Shard and Badge.
### [`ELEMENT`](/files/Reward#ELEMENT)
A list of string, holding blessing elements.
### [`WEAPON`](/files/Reward#WEAPON), [`MOVE`](/files/Reward#MOVE)
Two lists of strings, holding respectively weapon and movment type.

## [`PoL.py`](/files/Pawns-of-Loki)
### [`WEAPON_CATEGORY`](/files/Pawns-of-Loki#WEAPON_CATEGORY)
An object with a mask as key and a string as value, corresponding to weapon category.

## [`HO.py`](/files/Heroic-Ordeals)
### [`SERIES_BGM`](/files/Heroic-Ordeals#SERIES_BGM)
A list of lists of strings, representing the [background musics](https://feheroes.fandom.com/wiki/Background_Music) play on [Heroic Ordeals](https://feheroes.fandom.com/wiki/Heroic_Ordeals) maps, depending on the hero's origin.
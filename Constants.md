A list of all constants defined throughout files.

Note that constants are user defined variables, which are never changed. More global variables can be found on [Global variables](/Global-variables).

[[_TOC_]]

## [`util.py`](/files/Util)
### [`URL`](/files/Util#URL)
A string containing the path the [FeH Wiki's API](https://feheroes.fandom.com/wiki/Special:ApiSandbox).
### [`TODO`](/files/Util#TODO)
A string containing the string `TODO: `, which shall be displayed on a yellow background on a terminal.
### [`ERROR`](/files/Util#ERROR)
A string containing the string `EROOR: `, which shall be displayed on a red background on a terminal.
### [`ROMAN`](/files/Util#ROMAN)
A list of string representing roman numbers.
### [`DIFFICULTIES`](/files/Util#DIFFICULTIES)
A list of string representing the differents FeH difficulties, in ascending order.
### [`TIME_FORMAT`](/files/Util#TIME_FORMAT)
A string containing the format to use for time formatting.
### [`MIN_TIME`](/files/Util#MIN_TIME)
A string containing the minimum time ([epoch](https://en.wikipedia.org/wiki/Epoch_(computing))), formatted with [`TIME_FORMAT`](#time_format)
### [`MAX_TIME`](/files/Util#MAX_TIME)
A string containing the maximum time, formatted with [`TIME_FORMAT`](#time_format)

## [`mapUtil.py`](/files/Map-Util)
### [`USE_ALLY_STATS`](/files/Map-Util#USE_ALLY_STATS), [`USE_ENEMY_STATS`](/files/Map-Util#USE_ENEMY_STATS)
Two lists of string use to create the Unit Data. See [unit's properties](https://feheroes.fandom.com/wiki/Module:UnitData/doc#Unit_definition) for more information.

## [`reward.py`](/files/Reward)
### [`ITEM_KIND`](/files/Reward#ITEM_KIND)
A list of item's name, following ingame order. Some kind are still unknow, and are therefore left as the empty string (`""`).
### [`COLOR`](/files/Reward#COLOR)
A list of strings, representing the color use by Shard and Badge. Note that when there is no `Universal`, `Scarlet` is indexed as 0, and so on.
### [`AA_ITEM`](/files/Reward#AA_ITEM)
A list of strings, representing [Arena Assault's items](https://feheroes.fandom.com/wiki/Arena_Assault#Items), following ingame order.
### [`ELEMENT`](/files/Reward#ELEMENT)
A list of string, representing blessing elements. The first one is no blessing.
### [`FB_RANK`](/files/Reward#FB_RANK)
A list of strings, representing Forging Bonds rank, in ascending order.
### [`THRONE`](/files/Reward#THRONE)
A list of strings, representing Aether Raids thrones, in descending order.
### [`MOVE`](/files/Reward#MOVE)
A list of strings, representing move types use by the game, sort as in.
### [`WEAPON`](/files/Reward#WEAPON)
A list of strings, representing weapon types use by the game, sort as in.
### [`AETHER_STONE`](/files/Reward#AETHER_STONE)
A list of strings, representing some [Aether Stone](https://feheroes.fandom.com/wiki/Aether_Stone) type. Somehow outdated.
### [`DIVINE_CODES`](/files/Reward#DIVINE_CODES)
A list of strings, representing some [Divine Codes](https://feheroes.fandom.com/wiki/Divine_Codes) type. Currently empty as it as been automatized.

## [`Mission.py`](/files/Mission)
### [`SORTING_PATTERN`](/files/Mission#SORTING_PATTERN)
A list of objects, use to categorize missions.

Each object as a `value` and `pattern` fields, as strings, and may have a `nbQuests` field, as integer.

## [`TD.py`](/files/Tactics-Drills)
### [`TD_KIND`](/files/Tactics-Drills#TD_KIND)
A list of strings, representing the categories's name of [Tactics Drills](https://feheroes.fandom.com/wiki/Tactics_Drills).

## [`HO.py`](/files/Heroic-Ordeals)
### [`SERIES_BGM`](/files/Heroic-Ordeals#SERIES_BGM)
A list of lists of strings, representing the [background musics](https://feheroes.fandom.com/wiki/Background_Music) play on [Heroic Ordeals](https://feheroes.fandom.com/wiki/Heroic_Ordeals) maps, depending on the hero's origin.

## [`TT.py`](/files/Tempest-Trials)
### [`TT_DIFFICULTIES `](/files/Tempest-Trials#TT_DIFFICULTIES)
A list of strings, representing [Tempest Trials](https://feheroes.fandom.com/wiki/Tempest_Trials) stages name. Each stage is composed of the difficulty, the level of the initial enemies and the number of battles.

## [`FB.py`](/files/Forging-Bonds)
### [`COLORS`](/files/Forging-Bonds#COLORS)
A list of strings, representing the unit's color of a [Forging Bonds](https://feheroes.fandom.com/wiki/Forging_Bonds) event.

## [`LL.py`](/files/Lost-Lore)
### [`extraTeams`](/files/Lost-Lore#extraTeams)
A list of integer, representing the amount of lines necessary in order to get a new team in [Lost Lore](https://feheroes.fandom.com/wiki/Lost_Lore).

Will eventually disappear.

## [`PoL.py`](/files/Pawns-of-Loki)
### [`WEAPON_CATEGORY`](/files/Pawns-of-Loki#WEAPON_CATEGORY)
An object with a mask as key and a string as value. It represent the name of a weapon category.

Masks have been written in binary to make them easily understandable.

## [`EventMap.py`](/files/Event-Map)
### [`WEAPON_TYPE`](/files/Event-Map#WEAPON_TYPE)
A list of string corresponding to the name of a weapon (sword, bow, etc). Used with a type (silver, iron, etc) to create a weapon name.
### [`MAGIC_TYPE`](/files/Event-Map#MAGIC_TYPE)
A list of lists of strings, representing for each kind of magic the three first weapons.
### [`BEAST_TYPE`](/files/Event-Map#BEAST_TYPE)
A list of string, representing the beast's suffix corresponding to each move type.
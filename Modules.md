
[[_TOC_]]

## PersonalData.py

A module that is necessary but not provided, as they required personal information specific to each. It is use to get informations such as the location of the Fire Emblem Heroes files, or the user who will be use to perform posts.

For sensitiv information, such as password, it is recommand to store them on your environnement, and get them with `os.environ`.

The following globals are needed in order to use any other modules:

* `USER`: The Gamepedia/Fandom user name.
* `BOT`: The name of the bot. See [Special:BotPasswords](https://feheroes.fandom.com/wiki/Special:BotPasswords) for more information about bot creation.
* `PASSWD`: The password of the bot.
* `JSON_ASSETS_DIR_PATH`: The absolute path to the [`feh-assets-json`](https://github.com/HertzDevil/feh-assets-json)`/files/assets` folder on your device.
* `BINLZ_ASSETS_DIR_PATH`: The absolute path to the assets folder containing the unaltered binaries of the Fire Emblem Heroes assets on your device. You can follow the instructions on [this page](https://feheroes.fandom.com/wiki/Fire_Emblem_Heroes_Wiki:Extracting_game_assets) in order to get these.

The following variables are also recommended, as they may be needed at a later date:

* `WEBP_ASSETS_DIR_PATH`: The absolute path to the assets folder containing the unaltered files of the Fire Emblem Heroes assets on your device. If you extract data yourselves, it will be the same as `BINLZ_ASSETS_DIR_PATH`.
* `APK_ASSETS_DIR_PATH`: The absolute path to the assets folder of the Fire Emblem Heroes APK on your device. You can follow the same steps as above to get them, while navigating to folder `app` instead of `data`.

An example of this file can be:
```py
#! /usr/bin/env python3

from os import environ
from os.path import realpath, dirname

USER = environ["FEH_WIKI_USERNAME"]
BOT = environ["FEH_WIKI_BOT"]
PASSWD = environ["FEH_WIKI_BOT_PASSWD"]
BINLZ_ASSETS_DIR_PATH = environ["EMULATOR_ROOT"] + "/data/com.nintendo.zaba/files/assets/"
WEBP_ASSETS_DIR_PATH = BINLZ_ASSETS_DIR_PATH
JSON_ASSETS_DIR_PATH = dirname(realpath(__file__)) + "/feh-assets-json/files/assets/"
APK_ASSETS_DIR_PATH = environ["EMULATOR_ROOT"] + "/app/com.nintendo.zaba-1/base.apk/assets/"
```

## Bot scripts

### [map.py](/Modules/Map)

A script which generate pages of given map's ids and update's tags.

### [redirect.py](/Modules/Redirect)

A script which will create redirect pages for uploaded files.

### [categorize.py](/Modules/Categorize)

A script which add category on latest uploaded weapon sprites.

### plistSplitter.py

[A script](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/plistSplitter.py) which read each `.plist` files passed as parameters, look for the associated `.png` file, and split this one according to the plist.

Save each files on the directory `../Cropped/`, and fail when it cannot save files.

```bash
python3 plistSplitter.py [plist [...]]
```

### wepMgSplitter.py

[A script](https://gitlab.com/pival1302/FehWikiBot/-/blob/master/wepMgSplitter.py) which split each images passed as parameter into two image (56x64 and 128x64+48+0) corresponding to the part of tome sprites.

Save each files on the directory `../Cropped/`, and fail in case of error.

```bash
python3 wepMgSplitter.py [wep_mgXXX.webp [...]]
```

## Utils

### [util.py](/Modules/Util)

Define several constants, globals variables and functions which are used by most (if not all) other files.

### [wikiUtil.py](/Modules/Wiki-util)

Define several functions which will perform requests to the [Wiki's API](https://feheroes.fandom.com/wiki/Special:ApiSandbox).

### [mapUtil.py](/Modules/Map-util)

Define several functions which generate wikicode used on most pages.

### [reward.py](/Modules/Reward)

Define a single function, `parseReward` and several constants used for reward generation.

### [scenario.py](/Modules/Scenario)

Define some functions for the scenario part of pages.


## Maps

### [StoryParalogue.py](/Modules/Story-Paralogue)

Define functions to create [Story](https://feheroes.fandom.com/wiki/Story_Maps) and [Paralogue](https://feheroes.fandom.com/wiki/Paralogues) map pages, and their different sections.

### [TD.py](/Modules/Tactics-Drills)

Define functions to create [Tactics Drills](https://feheroes.fandom.com/wiki/Tactics_Drills) pages and its sections.

### [HO.py](/Modules/Heroic-Ordeals)

Define a function to create [Heroic Ordeals](https://feheroes.fandom.com/wiki/Heroic_Ordeals) pages.

### [DerivedMap.py](/Modules/Derived-maps), [DerivedMapSettings.py](/Modules/Derived-maps#derivedmapsettingspy)

Define functions to create [Squad Assault](https://feheroes.fandom.com/wiki/Squad_Assault) and [Chain Challenge](https://feheroes.fandom.com/wiki/Chain_Challenge) pages.

### [HB.py](/Modules/Hero-Battle)

Define several functions to create [Grand Hero Battle](https://feheroes.fandom.com/wiki/Grand_Hero_Battle_maps), [Bound Hero Battle](https://feheroes.fandom.com/wiki/Bound_Hero_Battle_maps), [Legendary Hero Battle](https://feheroes.fandom.com/wiki/Legendary_Hero_Battle_maps) and [Mythic Hero Battle](https://feheroes.fandom.com/wiki/Mythic_Hero_Battle_maps).

Define also functions to add [Limited Hero Battle](https://feheroes.fandom.com/wiki/Limited_Hero_Battle_maps) to an existing Hero Battle, as well as add revivals.

### [RD.py](/Modules/Rival-Domains)

Define functions to create [Rival Domains](https://feheroes.fandom.com/wiki/Rival_Domains) pages, querying the associated [Grand Conquests](https://feheroes.fandom.com/wiki/Grand_Conquests) map.

### [EventMap.py](/Modules/Event-maps)

Define functions to create [Event](https://feheroes.fandom.com/wiki/Event_maps) maps, as well as a function to dump a JSON file following Event map's creation's rules.

## Events

### [VGResult.py](/Modules/Voting-Gauntlet#vgresultpy)

Add scores to existing [Voting Gauntlet](https://feheroes.fandom.com/wiki/Voting_Gauntlet) event pages.

### [TT.py](/Modules/Tempest-Trials)

Define functions to create [Tempest Trials](https://feheroes.fandom.com/wiki/Tempest_Trials) event pages and its different sections.

### [FB.py](/Modules/Forging-Bonds)

Define functions to create [Forging Bonds](https://feheroes.fandom.com/wiki/Forging_Bonds) event pages, and add a revival to an existing one.

### [RS.py](/Modules/Rokr-Sieges)

Define functions to create [Røkkr Sieges](https://feheroes.fandom.com/wiki/Røkkr_Sieges) event pages. Some informations are still missing and need to be completed.

### [LL.py](/Modules/Lost-Lore)

Define functions to create [Lost Lore](https://feheroes.fandom.com/wiki/Lost_Lore) event pages and its different sections.

### [HoF.py](/Modules/Hall-of-Forms)

Define functions to create [Hall of Forms](https://feheroes.fandom.com/wiki/Hall_of_Forms) event pages.

### [MS.py](/Modules/Mjolnirs-Strike), [MSResult.py](/Modules/Mjolnirs-Strike#main)

Define functions to create [Mjölnir's Strike](https://feheroes.fandom.com/wiki/Mjölnir%27s_Strike) event pages, and add result to an existing one.

### [FP.py](/Modules/Frontline-Phalanx)

Define functions to create [Frontline Phalanx](https://feheroes.fandom.com/wiki/Frontline_Phalanx) event pages.

### [PoL.py](/Modules/Pawns-of-Loki)

Define functions to create [Pawns of Loki](https://feheroes.fandom.com/wiki/Pawns_of_Loki) event pages.

## Others

### [Accessory.py](/Modules/Accessory)

Define functions to create [Accessory](https://feheroes.fandom.com/wiki/Accessories) pages.

### [Mission.py](/Modules/Mission)

Define functions to create [Quests objects](https://feheroes.fandom.com/wiki/Module:Quest#defineQuest), which are use to generate [Quests](https://feheroes.fandom.com/wiki/Quests_and_Missions) on the wiki.

### [Resplendent.py](/Modules/Resplendent)

Define functions to update Heroes and Heroes' Quotes pages with informations about their [Resplendent](https://feheroes.fandom.com/wiki/Resplendent_Heroes) version.
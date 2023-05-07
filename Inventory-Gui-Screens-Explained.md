#### Table of Contents

1. [Overview](#overview)
2. [How To Open The Gui](#how-to-open-the-gui)
3. [Screens](#screens)
    1. [Choose A Language](#choose-a-language)
    2. [Choose A Config](#choose-a-config)
    3. [Choose A Type](#choose-a-type)
    4. [Choose A Biome](#choose-a-biome)
    5. [Choose A Feature](#choose-a-feature)

## Overview

There are two main ways to edit features with Ore-Control, one being by directly modifying the files in the data folder
of Ore-Control, or by using the build in inventory gui of Ore-Control, which is the focus of this wiki page.

<p>

In this wiki page we walk through each screen, of the inventory gui and look at what they represent and what you can set
in them.

## How To Open The Gui

But before we look at the individual screens, we should first talk about how to open the inventory gui in the first
place.
To open the gui use the command `/ore-control`, it will only work in game and <b>not</b> from the console.
You also need to be a server operator or have the permission `ore.control`, to run the command.

## Screens

### Choose A Language

<img src="https://i.imgur.com/R9m50xk.png" alt="Choose A Language Screen, highlighting the language items and useful links item" width="650">

When you first use the gui to edit a feature you are asked to choose a language.
This is a user specific setting and each user can choose their own language preference.

<p>

To select a language simple left-click on the item with the corresponding language.
After you left-clicked on one of the available languages a sign will appear in the mittel of the first row, as sean in
the picture below.
By left-clicking on this sign your language preference will be saved and the [Choose A Config](#choose-a-config) screen
will open.
If you want to change the language later you can do so in the [Choose A Config](#choose-a-config) screen.

<p>
<b>Choose A Language Screen after selecting a language:</b>

<img src="https://i.imgur.com/fCQCsuP.png" alt="Choose A Language After Screen, highlighting the language items, continue item and useful links item" width="650">

<p>

#### Items

The following items are present in the screen.

##### Languages

The Language items are a selection of multiple different items, each representing a different language the plugin
supports, currently does a german and english.
To select a language simply left-click the corresponding language item.

##### Continue

<img src="https://i.imgur.com/Ihag7Q3.png" alt="Choose A Language Screen Continue item close up" height="75">

The Continue item is visible once you chose a language.
By left-clicking on the continued item your chosen language will be saved and the [Choose A Config](#choose-a-config)
screen will open.

##### Useful Links

<img src="https://i.imgur.com/Vdw0mqO.png" alt="Choose A Language Screen Useful Links item close up" height="75">

The Useful Links item is present on most screens and when left-clicked, closes the inventory gui and displays some
useful links related to the screen the item is present.

### Choose A Config

<img src="https://i.imgur.com/2ZQ478t.png" alt="Choose A Config Screen, highlighting the language item, global config item, world configs items and useful links item" width="650">

The Choose A Config screen is opened after you chose your language or when you are using the `/ore-control` command and
a language is already set.
In it, you can select which world you want to configuration, you have thereby the option to change the values for a
specific world or to change it globally for all worlds.
Noteworthy is thereby that world specific settings have a higher priority than global settings and the resolution of
this priority is on a per settings basis.

<p>

To select a specific config simple left-click the corresponding item.
The Choose A Type screen will than be opened in which you can make further selections.

<p>

Other than selecting a config, you can also left-click the language item to go to
the [Choose A Language](#choose-a-language) screen, in which you can select another language.

#### Items

The following items are present in the screen.

##### Global Config

<img src="https://i.imgur.com/9qIkNKK.png" alt="Choose A Config Screen Global Config item close up" height="75">

The Global Config item represents all worlds and changing settings in this config will affect all worlds, if no world
specific settings are present.
To select the global config simply left-click the item.

##### World Configs

<img src="https://i.imgur.com/W0EIxuY.png" alt="Choose A Config Screen World Configs item close up" height="75">

The World Configs items are a selection of multiple different items, each representing a different world, which is
currently loaded on the server, or which was at any point in time loaded on the server, when also the plugin was
present.
To select a world config simply left-click the corresponding world config item.

##### Language

<img src="https://i.imgur.com/qC9NpAq.png" alt="Choose A Config Screen Language item close up" height="75">

By left-clicking the Language item you can select your personal language.

##### Useful Links

<img src="https://i.imgur.com/7iXHh53.png" alt="Choose A Config Screen Useful Links item close up" height="75">

The Useful Links item is present on most screens and when left-clicked, closes the inventory gui and displays some
useful links related to the screen the item is present.

### Choose A Type

<img src="https://i.imgur.com/fexpvJj.png" alt="Choose A Type Screen, highlighting the back item, extra values item, biome specific item, while world item and useful links item" width="650">

The Choose A Type screen is opened after you chose a world config or the global config in the Choose A Config screen.
In this screen you have two main options.
You can either choose to change the feature generation for the whole world or on a per biome basic. To select one option
simply left-click on the corresponding item.

<p>

Similar to how world specific settings have a higher priority than global settings, biome specific settings have a
higher priority than whole world settings. The resolution of this priority is on a per settings basis.

<p>

There is also the option to change some extra values, such as disabling big ore veins from generation. To open the extra
values menu simply left-click the item.

#### Items

The following items are present in the screen.

##### Biome Specific

<img src="https://i.imgur.com/PlkgMpF.png" alt="Choose A Type Screen Biome Specific item close up" height="75">

The Biome Specific item allows to change settings on a per biome level.
To open the biome selection simply left-click the item.

##### Whole World

<img src="https://i.imgur.com/sO7ynZR.png" alt="Choose A Type Screen Whole World item close up" height="75">

The Whole World item allows to change settings for the whole word.
To open the feature selection simply left-click the item.

##### Extra Values

<img src="https://i.imgur.com/qK1vEQI.png" alt="Choose A Type Screen Extra Values item close up" height="75">

The Extra Values item allows to change some special settings of a world.
To open the extra values selection simply left-click the item.

##### Back

<img src="https://i.imgur.com/86atXqH.png" alt="Choose A Type Screen Back item close up" height="75">

By left-clicking the Back item you go back to the Choose A Config screen.

##### Useful Links

<img src="https://i.imgur.com/tPx66rk.png" alt="Choose A Type Screen Useful Links item close up" height="75">

The Useful Links item is present on most screens and when left-clicked, closes the inventory gui and displays some
useful links related to the screen the item is present.

### Choose A Biome

<img src="https://i.imgur.com/T34mFnk.png" alt="Choose A Biome Screen, highlighting the back item, previous page item, next page item, biome items and useful links item" width="650">

The Choose A Biome screen is opened after you choose the biome specific option in the Choose A Type screen.
In this screen you can select the biome you want to change the generation of.
Only biomes which are present in the world (or all biomes if the global config was chosen) are shown.
To select a biome simply left-click the corresponding item.

<p>

Since there are many biomes, there are several pages of biomes from which you can choose.
To change the page simply left-click on the previous page or next page item on the upper corners.

#### Items

The following items are present in the screen.

##### Biomes

<img src="https://i.imgur.com/HZzVxeB.png" alt="Choose A Biome Screen Biome item close up" height="75">

The Biomes items are a selection of multiple different items, each representing a different biome, which is present in
the selected world config (or all biomes of the server if the global config was chosen).
To select a biome simply left-click the corresponding biome item.

##### Previous Page

<img src="https://i.imgur.com/Y3lsbdm.png" alt="Choose A Biome Screen Previous Page item close up" height="75">

The Previous Page item allows to change the current page of shown biomes.
It is only present if it is not the first page.
To go to the previous page simply left-click the item.

##### Next Page

<img src="https://i.imgur.com/0z3HO38.png" alt="Choose A Biome Screen Next Page item close up" height="75">

The Next Page item allows to change the current page of shown biomes.
It is only present if it is not the last page.
To go to the next page simply left-click the item.

##### Back

<img src="https://i.imgur.com/KzVmgB9.png" alt="Choose A Biome Screen Back item close up" height="75">

By left-clicking the Back item you go back to the Choose A Type screen.

##### Useful Links

<img src="https://i.imgur.com/kgVZJTM.png" alt="Choose A Biome Screen Useful Links item close up" height="75">

The Useful Links item is present on most screens and when left-clicked, closes the inventory gui and displays some
useful links related to the screen the item is present.

### Choose A Feature

<img src="https://i.imgur.com/aqq9tvd.png" alt="Choose A Feature Screen, highlighting the back item, previous page item, next page item, feature items and useful links item" width="650">

The Choose A Feature screen is opened after you choose the whole world option in the Choose A Type screen or choose a
biome in the Choose A Biome screen.
In this screen you can select the feature you want to change the generation of.
Only features which are present in the world (or in the biome if a specific biome was chosen) are shown.
To select a feature simply left-click the corresponding item.

<p>

Since there are many features, there are several pages of features from which you can choose.
To change the page simply left-click on the previous page or next page item on the upper corners.

#### Items

The following items are present in the screen.

##### Features

<img src="https://i.imgur.com/SKNcZZM.png" alt="Choose A Feature Screen Feature item close up" height="337">

The Feature items are a selection of multiple different items, each representing a different feature, which is present
in the selected world config (or the biome if one was chosen).
The item shows the current settings of the feature, where the color indicates the origin of the setting.

Short description of the colors:

- Green: Whole world setting
- Dark Green: Biome specific setting
- Blue: Global world setting
- Dark Blue: Global biome specific setting
- Red: Default setting
- Dark Purple: Default biome specific setting
- Gray: Unknown

To select a feature simply left-click the corresponding biome item.

##### Previous Page

<img src="https://i.imgur.com/0fkAK42.png" alt="Choose A Feature Screen Previous Page item close up" height="75">

The Previous Page item allows to change the current page of shown features.
It is only present if it is not the first page.
To go to the previous page simply left-click the item.

##### Next Page

<img src="https://i.imgur.com/nQFsThY.png" alt="Choose A Feature Screen Next Page item close up" height="75">

The Next Page item allows to change the current page of shown features.
It is only present if it is not the last page.
To go to the next page simply left-click the item.

##### Back

<img src="https://i.imgur.com/6ihLaoZ.png" alt="Choose A Feature Screen Back item close up" height="75">

By left-clicking the Back item you go back to the Choose A Type or Choose A Biome screen.

##### Useful Links

<img src="https://i.imgur.com/fZuDKzl.png" alt="Choose A Feature Screen Useful Links item close up" height="75">

The Useful Links item is present on most screens and when left-clicked, closes the inventory gui and displays some
useful links related to the screen the item is present.
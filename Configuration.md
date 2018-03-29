Short of modifying the code directly, there are three primary places to modify the behavior and settings of kcauto-kai: the command line via [command line arguments](#command-line-arguments), the [config file](#config-file)(s), and the [globals file](#globals-file). Each have their purpose and assumptions made on how often they need to or should be modified.

***

### Command line arguments

> *Main page: [Command Line Arguments](/mrmin123/kcauto-kai/wiki/Command-Line-Arguments)*

Adding additional command line arguments when running kcauto-kai opens up some additional functionality, primarily meant for advanced/power users or debugging purposes.

***

### Config file

The config file (`config.ini` or other files based off of it) contains much of the user-editable settings for kcauto-kai. Changes to this file, and thus the settings in this file, are hot-reloadable, meaning that they can take effect without stopping and restarting kcauto-kai. Due to its length and complexity of the config file the documentation is split into sections:

* [General](https://github.com/mrmin123/kcauto-kai/wiki/Config---General-section)
* [ScheduledSleep](https://github.com/mrmin123/kcauto-kai/wiki/Config---ScheduledSleep-section) (WIP)
* [Expedition](https://github.com/mrmin123/kcauto-kai/wiki/Config---Expeditions-section) (WIP)
* [PvP](https://github.com/mrmin123/kcauto-kai/wiki/Config---PvP-section) (WIP)
* [Combat](https://github.com/mrmin123/kcauto-kai/wiki/Config---Combat-section) (WIP)
* [ShipSwitcher](https://github.com/mrmin123/kcauto-kai/wiki/Config---ShipSwitcher-section) (WIP)
* [Quests](https://github.com/mrmin123/kcauto-kai/wiki/Config---Quests-section) (WIP)

***

### Globals file

> *Main page: [Globals](/mrmin123/kcauto-kai/wiki/Globals) (WIP)*

`kca_globals.py` contains some additional settings meant for the advanced/power user of kcauto-kai. The variables contained in this file vary in scope and consequences across kcauto-kai's functionality.
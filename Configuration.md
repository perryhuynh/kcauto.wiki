Short of modifying the code directly, there are three primary places to modify the behavior and settings of kcauto: the command line via [command line arguments](#command-line-arguments), the [config file](#config-file)(s), and the [globals file](#globals-file). Each have their purpose and assumptions made on how often they need to or should be modified.

***

### Command line arguments

> *Main page: [Command Line Arguments](/mrmin123/kcauto/wiki/Command-Line-Arguments)*

Adding additional command line arguments when running kcauto opens up some additional functionality, primarily meant for advanced/power users or debugging purposes.

***

### Config file

The config file (`config.ini` or other files based off of it) contains much of the user-editable settings for kcauto. Changes to this file, and thus the settings in this file, are hot-reloadable, meaning that they can take effect without stopping and restarting kcauto. Due to its length and complexity of the config file the documentation is split into sections:

* [General](/mrmin123/kcauto/wiki/Config:-General-section)
* [ScheduledSleep](/mrmin123/kcauto/wiki/Config:-ScheduledSleep-section)
* [ScheduledStop](/mrmin123/kcauto/wiki/Config:-ScheduledStop-section)
* [Expedition](/mrmin123/kcauto/wiki/Config:-Expeditions-section)
* [PvP](/mrmin123/kcauto/wiki/Config:-PvP-section)
* [Combat](/mrmin123/kcauto/wiki/Config:-Combat-section)
* [ShipSwitcher](/mrmin123/kcauto/wiki/Config:-ShipSwitcher-section)
* [Quests](/mrmin123/kcauto/wiki/Config:-Quests-section)

***

### Globals file

> *Main page: [Globals](/mrmin123/kcauto/wiki/Globals)*

`kca_globals.py` contains some additional settings meant for the advanced/power user of kcauto. The variables contained in this file vary in scope and consequences across kcauto's functionality.
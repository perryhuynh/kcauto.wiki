The `[General]` section of the kcauto-kai config file specifies general run-time configuration at the Kantai Collection game level or higher that do not necessarily fall under any other category.

#### `Program`
The program/window name of your Kancolle container. This string is used by Sikuli to focus on the game, and should be a substring of (contained within) the name of your Kancolle window. Unicode characters are not permitted.

> **Examples**: `Chrome`, `Firefox`, `KanColleViewer`, `KanColleTool Viewer`, `Electronic Observer`, etc

#### `JSTOffset`

The machine's offset from JST in whole hours. Relevant primarily to the PvP and Quest modules, as this value is used to approximate when PvP and Quests reset in-game.

> **Valid values**: any integer, in hours

#### `Pause`

Whether or not kcauto-kai should be paused or not. Primarily for use with the hot-reload capability to pause an already-running kcauto-kai instance. Check the [FAQ](https://github.com/mrmin123/kcauto-kai/wiki/FAQ#-what-are-the-safe-periods-when-the-user-can-interact-with-the-game-or-machine-while-kcauto-kai-is-running) for the safe periods during which it typically safe to interact with the machine and set the Pause state.

> **Valid values**: `True` to pause, `False` to resume
The `[Combat]` section of the config file configures the Combat module of kcauto-kai.

#### `Enabled`

Whether or not the Combat module of kcauto-kai should be enabled.

> **Valid values**: `True` to enable the Combat module, `False` to disable

#### `Engine`

Specify which Combat engine kcauto-kai should use for sorties. The Live Combat engine automatically tracks your fleet's position as it travels around the map and automatically chooses the formation and night battle based on the node details specified in the map's corresponding JSON file. The Legacy Combat engine defaults every node to Line Ahead/Combinedfleet Formation 4 and declined night battle. Overriding this requires specifying the formations and night battles by the combat node count (see [`Formations`](#Formations) and [`NightBattles`](#NightBattles), respectively). Overriding the formation and night battle by combat node count also works for the Live engine. The Live Combat engine also supports overriding formation and night battle by the Node name.

> **Valid values**: `live` for the Live Combat engine, `legacy` for the Legacy Combat engine

#### `FleetMode`

*Optional.* Specify which type of fleet the sortieing fleet is. This value is used during pre-sortie checks, post-combat damage checks, automatic FCF resolution, for tracking the fleet's position in the Live Combat engine, and for filtering which ships to repair.

> **Valid values**: ` ` (empty string represents the standard fleet), `ctf`, `stf`, `transport`, `striking`

#### `Map`

Specify which map to sortie the fleet to. Event maps (E-1, and so forth) are only valid when there is an Event occurring **and** kcauto-kai has been updated with the necessary assets for the maps (map panel image and map JSON). Please check the issue tracker for an [issue marked with the event tag](https://github.com/mrmin123/kcauto-kai/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Aevent+) when an event is occurring. Typically these assets are maintained in a separate branch for the duration of the event.

> **Valid values*: `1-1` ~ `6-5`, `E-1` ~ `E-8` (when applicable)

#### `CombatNodes`

*Optional.* Max number of combat nodes the fleet should go through. After hitting this number of combat nodes, kcauto-kai will retreat from battle.

> **Valid values*: any positive integer

#### `NodeSelects`

*Optional.* Comma delimited list of any node selects to do, specified in the format [current node]>[selected node]. Coordinates are specified in the map's corresponding JSON file.

> **Examples**: `A>E, B>F` means that if the fleet is at node A, node E will be selected, and if the fleet is at node B, node F will be selected

#### `Formations`

*Optional.*

> **Examples**:

#### `NightBattles`

*Optional.*

> **Examples**:

#### `RetreatLimit`

> **Valid values**: `heavy`, `moderate`, `minor`

#### `RepairLimit`

> **Valid values**: `heavy`, `moderate`, `minor`

#### `RepairTimeLimit`

#### `LBASGroups`

*Optional.* Comma delimited list of LBAS groups to enable for the sortie.

> **Valid LBAS groups**: `1` ~ `3`

#### `LBASGroup1Nodes`

*Optional.* 

#### `LBASGroup2Nodes`

*Optional.* 

#### `LBASGroup3Nodes`

*Optional.* 

#### `MiscOptions`

*Optional.* 

> **Valid options**: `CheckFatigue`, `ReserveDocks`, `PortCheck`, `ClearStop`
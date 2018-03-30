The `[ShipSwitcher]` section of the config file configures the ShipSwitcher module of kcauto-kai.

#### `Enabled`

Whether or not the ShipSwitcher module of kcauto-kai should be enabled.

> **Valid values**: `True` to enable the ShipSwitcher module, `False` to disable

#### `Slot1Criteria` ~ `Slot6Criteria`

*Optional.* Comma-separated list of criteria. At least one criteria is required if kcauto-kai is to switch ships for the designated slot.

* `damage` &mdash; ship in slot will be switched out if it at or above the `RepairLimit` threshold set in the [Combat section](mrmin123/kcauto-kai/wiki/Config:-Combat-section#repairlimit) of the config, or if the ship is being repaired.
* `fatigue` &mdash; ship in slot will be switched out if it fatigued.
* `sparkle` &mdash; ship in slot will be switched out if is sparkled. Please note that kcauto-kai has no way of knowing **how** sparkled a ship is, so a ship may be swapped out with 50 morale since it is still considered sparkled.

> **Valid criteria**: `damage`, `fatigue`, `sparkle`

#### `Slot1Ships` ~ `Slot6Ships`

*Optional.* Comma-separated list of ships or category of ships to switch into the slot. At least one entry is required if kcauto-kai is to switch ships for the designated slot.

There are three ways to specify ships or categories: by position in the shiplist, by ship name (I-13, I-8, etc), and by class (AO, SS, SSV, etc). Please note that it is not possible to mix these three different methods for one slot. For specifying by ship name and class, it is also possible to filter on levels, heart-lock states, and ring-states. Due to the complexity of this section, it is strongly recommended that the [webUI](https://mrmin123.github.io/kcauto-kai/) be used to generate the config when using the ShipSwitcher.

* By position in shiplist &mdash; the format is `P:[shiplist sort]:[start count from]:[count offset]`
  * `shiplist sort` &mdash; `N` for sorting by date acquired, `C` for sorting by class, `L` for sorting by level
  * `start count from` & mdash; `S` for starting the offset count from the start of the list, `E` for starting the offset count from the end of the list
  * `count offset` &mdash; an integer indicating which entry the desired ship is, relative to the start or end of the list specified in the previous section
  * > **Examples**: `P:C:E:1` for the last (1st from the end) ship in the shiplist when sorting by class, `P:N:S:53` for the 53rd ship from the start of the shiplist when sorting by date acquired
* By ship name &mdash; the format is `S:[ship name]:[level filter]:[lock filter]:[ring filter]`
  * `ship name` &mdash; corresponding name of the generated asset for the ship, with the asset name being in the format `shiplist_ship_[ship name].png`. The assets for submarines have already been created (ex: `I-8`, `I-168`, etc), but any other ships will need their asset generated manually by the user
  * `level filter` & mdash; `>##` to only select ships above the specified level, `<##` to only select ships below the specified level, or `_` to not filter on levels at all
  * `lock filter` &mdash; `L` to only select ships that are heart-locked, `N` to only select ships that are not heart-locked, or `_` to not filter on heart-locks at all
  * `ring filter` &mdash; `R` to only select ships that are ringed, `N` to only select ships that are not ringed, or `_` to not filter on rings at all
  * > **Examples**: `S:I-8:>50:L:_` to select any I-8s that are over level 50 and are locked, `S:I-168:_:_:R` to select any I-168s that are ringed
* By class &mdash; the format is `C:[ship class]:[level filter]:[lock filter]:[ring filter]`
  * `ship class` &mdash; class of ships to switch in (ex: `AO`, `SS`, `CAV`, etc)
  * `level filter` & mdash; `>##` to only select ships above the specified level, `<##` to only select ships below the specified level, or `_` to not filter on levels at all
  * `lock filter` &mdash; `L` to only select ships that are heart-locked, `N` to only select ships that are not heart-locked, or `_` to not filter on heart-locks at all
  * `ring filter` &mdash; `R` to only select ships that are ringed, `N` to only select ships that are not ringed, or `_` to not filter on rings at all
  * > **Examples**: `C:CAV:>50:L:N` to select any CAVs that are over level 50, are locked, but not ringed, `C:DD:_:_:_` to select any DDs
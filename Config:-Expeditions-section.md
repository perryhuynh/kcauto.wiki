The `[Expedition]` section of the config file configures the Expedition module of kcauto-kai.

#### `Enabled`

Whether or not the Expedition module of kcauto-kai should be enabled. Even if the Expedition module is disabled, kcauto-kai will be able to receive expeditions, but it will not send them back out.

> **Valid values**: `True` to enable the Expedition module, `False` to disable

#### `Fleet2`, `Fleet3`, and `Fleet4`

*Optional.* Comma-delimited list of expeditions the specified Fleet should be randomly sent to. Please note that kcauto-kai **does not** validate your fleets or check for a successful or failed expedition. It is up to the user to ensure that the specified fleet has a valid composition for the specified expeditions. A Fleet with no expeditions specified will be ignored by kcauto-kai.

For non-Event and Event Node and Boss Support expeditions, please take care to not specify any other expedition for the fleet. These expeditions are automatically reset after a combat sortie and the re-dispatched at the beginning of the next cycle.

> **Supported expeditions**: `1` ~ `40`, `9998` (Event Node Support), `9999` (Event Boss Support)
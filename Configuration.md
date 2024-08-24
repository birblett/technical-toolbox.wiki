Technical Toolbox is a relatively configurable mod, and all of its options can be configured in-game or in your favorite text editor.

***

## Command

Configuration may be done via the `/toolbox` command, and will read to and write from `saves/<world>/toolbox.conf`, meaning every world has its own set of configurations.

### Command tree

`/toolbox`<br/>
&nbsp; &nbsp; ⌞`reload_configs` - Reloads configured options, fully overwriting existing configurations. Requires permission level 4 (op).<br/>
&nbsp; &nbsp; ⌞`save_configs` - Writes all current configured options to disk. Requires permission level 4 (op).<br/>
&nbsp; &nbsp; ⌞`config <option>` - provides info relating to the specified option if not continued.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`<value>` - sets the provided configuration option to the given value. Requires permission level 4 (op).<br/>

### Viewing
Configuration-related information can be viewed with `/toolbox config <option>`. By default this is available to all users, but this can be changed via the `configViewPermissionLevel` option. It will provide the current value of the configuration option as well as the default value if the two are different.

### Modifying
Configurations can be modified by extending the previous command to `/toolbox config <option> <value>`. If the provided value is not a valid value, it will send an error message detailing the types of values allowed.

### Saving

Configurations are viewable by all users by default. Default configuration options will not be saved on server close, world quit, or `/toolbox save_configs` unless otherwise specified. Configuration options not specified within the configuration file will use their default values. 

### Loading and reloading

When loading configuration options on world load or `/toolbox reload_configs`, existing configuration options, including default values, will be completely overwritten even if not specified in `toolbox.conf`.

***

## File structure

The configuration file `toolbox.conf` is generated in the the `saves/[your_world]` directory on world load if not already present. When modifying this file, you MUST have console access or operator permissions to run `/toolbox reload_configs` in order for new configurations to be applied. If not reloaded, these will be overwritten on world close. Alternatively, modifying the configurations while the server is off will allow those configurations to be applied the next time it's loaded. 

Configurations in `toolbox.conf` follow the format `option: value`, one per line. An example of a valid configuration file is provided below:

#### **`toolbox.conf`**
```
configWriteOnChange: true
cameraPermissionLevel: 0
```

***

## All options

### Toolbox command
* `configViewPermissionLevel` - Permission level required to view configurations. Only accepts values in range [0, 4]. **Default**: `0`
* `configWriteOnChange` - If enabled, changing configurations will also write to storage. **Default**: `false`
* `configWriteOnlyChanges` - If enabled, only non-default configurations will be written to storage. **Default**: `true`

### Alias command

* `aliasDefaultPermission` - The default permission level required to execute an alias, if one is not specified. **Default**: `0`
* `aliasDefaultSilent` - Whether aliases should execute silently or not. **Default**: `false`
* `aliasInstructionLimit` - The maximum number of instructions an alias program can execute before stopping automatically. **Default**: `50000`
* `aliasMaxRecursionDepth` - The maximum depth of recursive alias calls. **Default**: `500`
* `aliasCompileOnModification` - Whether aliases should compile automatically when modified or not. **Default**: `true`
* `aliasRecycleBinSize` - Sets the size of the per-world alias recycle bin. **Default**: `50`

### Camera command
* `cameraCommand` - Camera command string. **Default**: `cam`
* `cameraGeneratesChunks` - Whether players in camera mode should load chunks. Separate from the similar gamerule. **Default**: `false`
* `cameraCanSpectate` - Whether players in camera mode can spectate (take the perspective of) another entity. **Default**: `false`
* `cameraCanTeleport` - Whether players in camera mode are allowed to teleport to other players. **Default**: `false`
* `cameraConsoleLogging` - The logging level of camera command actions. Accepts `none` (no logging), `command` (logs command usage), and `spectate` (logs command usage as well as spectate and teleport actions). **Default**: `none`
* `cameraPermissionLevel` - Default permission level required to execute the camera command. Only accepts values in range [0, 4]. **Default**: `4`

### Stat command
* `statTrackPermissionLevel` - Permission level required to use the `/stat track` subcommand. **Default**: `0`
* `statModifyPermissionLevel` - Permission level required to modify stats.  **Default**: `4`
* `statRefreshOnModify` - Whether stats refresh automatically when modified.  **Default**: `true`
* `statRefreshPermissionLevel` - Default permission level to refresh stats forcefully.  **Default**: `4`

### Crafter and copper bulb
* `copperBulbEnabled` - Whether the copper bulb recipe is enabled or not. Note that this will not disable crafter blocks or items, or prevent the crafting of waxed bulb variants. **Default**: `false`
* `copperBulbDelay` - The cooldown, in game ticks, of copper bulbs. Setting this to `0` will cause it to activate and deactivate without any delay. Only accepts non-negative values. **Default**: `0`
* `crafterEnabled` - Whether the crafter recipe is enabled or not. Note that this will not disable crafter blocks or items. **Default**: `false`
* `crafterCooldown` - The cooldown, in game ticks, of crafters. Setting this to `0` will cause it to activate and deactivate without any delay, while setting this to `1` will restore the pre-23w46a behavior. Only accepts non-negative values. **Default**: `4`
* `crafterQuasiPower` - Whether crafters can be quasi-powered or not. **Default**: `false`
* `useTranslatableText` - Whether crafters and copper bulbs will use translatable text for their names. Note that existing items and blocks will not be changed with this option; it only applies to newly obtained items or placed blocks. **Default**: `false`
### Mechanics
* `mechanicUpdateSkipping` - Whether trapdoor update skipping in 1.20+ should be allowed. **Default**: `false`
* `mechanicDisablePoiPropertyCheck` - Whether portal POIs should ignore the check for a portal block when validating nether portal teleport locations. **Default**: `false`
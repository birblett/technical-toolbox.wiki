Functionally similar to the [Carpet Mod camera Scarpet app](https://github.com/gnembon/fabric-carpet/wiki/Built-in-Scarpet-apps#camera-app-camerasc), but with additional configurable options. Allows players to rapidly swap between their current game mode and spectator mode. All statuses, including fire tick time, fall distance, status effects, etc. will be restored on exiting camera mode.

***

## List of configurable options

This is a relatively detailed description of what each option does. Defaults and accepted values can be found on the [configuration page](https://github.com/birblett/technical-toolbox/wiki/Configuration#camera-command).

* `cameraCommand` - Determines the command string used to enter camera mode. This is `/cam` by default, but can be changed to basically anything.
* `cameraGeneratesChunks` - Whether players in camera mode should load chunks. This is entirely separate from the `spectatorsGenerateChunks` gamerule and will override it if the gamerule is set to `true` but this option is set to `false`.
* `cameraCanSpectate` - Whether players in camera mode can spectate (take the perspective of) another entity. If enabled, this action can also be tracked through logging, if enabled.
* `cameraCanTeleport` - Whether players in camera mode are allowed to teleport to other players. If enabled, this action can also be tracked through logging, if enabled.
* `cameraConsoleLogging` - The logging level of camera command actions. Accepts `none` (no logging), `command` (logs command usage), and `spectate` (logs command usage as well as spectate and teleport actions). Logs will be outputted to the console.
* `cameraPermissionLevel` - Default permission level required to execute the camera command. As the default is `4`, this configuration must be changed to allow for camera mode usage.
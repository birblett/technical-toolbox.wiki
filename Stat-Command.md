Minecraft provides in-game scoreboards to track statistics like blocks mined or time played, but in addition to being sometimes inconvenient to set up, vanilla scoreboards are displayed globally to all players with little customization in how they are displayed outside of teams. Technical Toolbox aims to address this with the `/stat` command, which allows tracking of individual stats, groups of stats, as well as applying a multiplier or divisor to them (such as if you want to be able to see the number of minutes played, instead of game ticks). Objectives displayed via the `/stat` command will display per-player, instead of serverwide. These are currently reset on log-out, but in the future preferences will be serialized.

## Command Tree
`/stat`<br/>
&nbsp; &nbsp; ⌞`track`<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`reset` - If no further options are provided, clears sidebar, list, and playername display slots.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`below_name/list/sidebar` - Clears the stat associated with the provided display slot.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`criterion <criterion> below_name/list/sidebar` - Tracks a single criterion and displays it in the given slot. Uses translatable text for the display.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`compound <compound_stat> below_name/list/sidebar` - Tracks a single criterion and displays it in the given slot. Uses translatable text for the display.<br/>
&nbsp; &nbsp; ⌞`compound`<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`add <name> <display_text>` - Initializes a new empty compound.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`modify <name>`<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`modifier <modifier>` - Sets the numeric modifier to be applied.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`modifier_mode multiply/divide` - Determines how the modifier should be applied.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`remove` - Removes the selected compound from the scoreboard.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`track <criterion>` - Starts tracking the provided criterion.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`untrack <criterion>` - Stops tracking the provided criterion.<br/>
&nbsp; &nbsp; ⌞`refresh` - Forcibly refreshes all existing stats.

## List of configurable options

This is a relatively detailed description of what each option does. Defaults and accepted values can be found on the [configuration page](https://github.com/birblett/technical-toolbox/wiki/Configuration#stat-command).

* `statTrackPermissionLevel` - Permission level required to use the `/stat track` subcommand. Defaults to `0` - this can be set higher and aliased to if restricting the type of stats tracked is preferable.
* `statModifyPermissionLevel` - Permission level required to modify stats. Defaults to `4`.
* `statRefreshOnModify` - Whether stats refresh automatically when modified. Defaults to `true`, but if the minor lag on refresh is a concern, this can be disabled in favor of using `/stat refresh`.
* `statRefreshPermissionLevel` - Default permission level to refresh stats forcefully. Defaults to `4`.

## Single Criteria
`/stat track criterion <criterion> below_name/list/sidebar` will allow for tracking single, unmodified criteria. If the stat is not yet being tracked or has not been initialized, all existing player values regarding the selected criteria will be refreshed. If a desync between the displayed stat and actual stat happens somehow (this should not be possible, but just in case), or if the `statRefreshOnModify` configuration option is set to false, `/stat refresh` can be used with operator permissions to refresh all existing tracked stats.

## Compound Stats
Compound stats provide more complex functionality for scoreboard-tracked stats. It allows for automatic summation of multiple stats at once without significantly impacting performance as well as applying a multiplier or divisor to the displayed stat. `/stat compound add <name> <display_text>` will create a new empty compound stat with a multiplier of 1. Further criteria and modifications can be applied via the `/stat compound modify` subcommand, which is only usable by operators by default. Like the single criteria tracker, making modifications will automatically refresh tracked scores which may be laggy with a large number of players and tracked criteria, but this can be mitigated by disabling `statRefreshOnModify` as before. In the future, there will be an option to disable non-whitelisted players from showing up.

## Save Format and Global Stats
Stats are saved locally in `<save>/technical_toolbox/compound_stats.conf`. Each line in this file represents an entry, which should all follow the format `<name> <display_text> <modifier>: <space_separated_criteria>`. If new entries are added to this file, they will automatically be initialized on world load. An example file is available [here](https://github.com/birblett/technical-toolbox/blob/1.21/examples/stats/compound_stats.conf) and below:

#### `compound_stats.conf`
```
playtime_minutes "Playtime (minutes)" /1200.0: minecraft.custom:minecraft.play_time
playtime_hours "Playtime (hours)" /72000.0: minecraft.custom:minecraft.play_time
```

Stats can be tracked and loaded globally from `<.minecraft>/config/technical_toolbox/compound_stats.conf`. These will override existing stats in the local save folder.
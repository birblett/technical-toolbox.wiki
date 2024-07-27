Aliases are a tool for server admins and op-level players to create aliases and scripts for automation of simple tasks and are conceptually similar to functions, but with a higher degree of configurability. They also serve as a way to bypass permission level requirements on certain commands. Examples may include creating aliases of `/data` or `/execute`, which can be time consuming or awkward to type out. Aliases may be a single command aliased to a shorter command string or a sequence of commands, and can accept user-defined arguments. If an alias is a script (multiple commands executed sequentially), a command failing will terminate the execution of the script.

## Command
The in-game `/alias` command allows for creating, viewing, and modifying aliases in-game, and will read from/save to the `saves/<world>/toolbox_aliases/` directory, meaning every world has its own set of aliases. **Important note:** if modifying alias files instead of modifying them ingame, you MUST use `/alias reload` to have the changes reflected. Additionally, they will be overwritten on world close if this sync is never done.

## Command tree
All of the following subcommands (with the exception of `/alias list`) require op-level permission (4) to use. Note that the alias will not do any validation of the commands.

`/alias`<br/>
&nbsp; &nbsp; ⌞`list` - Lists all aliases the user has permissions to use.<br/>
&nbsp; &nbsp; ⌞`reload` - Reloads all aliases, fully overwriting existing aliases.<br/>
&nbsp; &nbsp; ⌞`save` - Saves all current aliases to storage, each with its own file corresponding to `<alias_name>.alias`. The alias directory will not be cleared beforehand.<br/>
&nbsp; &nbsp; ⌞`add <alias> <command>` - Creates a new alias of the specified command.<br/>
&nbsp; &nbsp; ⌞`remove <alias>` - Removes the specified alias if it exists.<br/>
&nbsp; &nbsp; ⌞`modify <alias>` - Provides info relating to the specified alias if not continued.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`add <command>` - Adds a command to the end of the alias.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`insert <pos> <command>` - Inserts a command at the specified position.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`set <pos> <command>` - Overwrites the command at the specified position.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`remove <pos>` - Removes the command at the specified position. Cannot remove the last line in an alias.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`permission <0-4>` - Sets the required permission level for the command.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`silent <true/false>` - Determines whether the command should provide feedback to the player or not.<br/>

## Structure
Aliases are stored as alias files named `<alias_name>.alias`. Alias files are formatted as follows:

#### `alias_format_example.alias`
```
Alias: <name>
Permission: <required permission level>
Argument separator: <argument separator>
Silent: <true/false>
Command list:
command1
command2
...
commandN
```

The alias argument is required, as it will determine the name of both the alias and command. The filename is irrelevant, but keep in mind that it will be completely deleted if different from the name. The permission level, argument separator, and silent field are not required, and will default to their world-specific default values (`0`, `,`, and `false` respectively) if not specified. These default values can be tweaked via the `/toolbox config` command, under the options `aliasDefaultPermission`, `aliasDefaultSeparator`, and `aliasDefaultSilent`.

## Execution
Adding an alias also registers it as a usable command under its name. For example, doing `/alias add c gamemode creative` will bind `/c` to `/gamemode creative`. If an alias has multiple commands, commands will be executed sequentially, but halt whenever a command fails to execute. Take the following alias, for example:

#### `alias_example.alias`
```
Alias: alias_example
Argument separator: ","
Command list:
effect give @s regeneration 10
effect give @s strength 10
gamemode crative
effect give @s resistance 10
```

Using `/alias_example` will give the user regeneration and strength for 10 seconds each. However, "creative" is misspelled as "crative"; this causes the script to halt execution there immediately, and the resistance will not be granted. Note here that the argument separator does nothing, as there are no arguments.

## Arguments
Users can define arguments within aliases by simply using `{$argName}` to specify a position where an argument should be. Arguments are automatically parsed based on their name, and the same argument can be treated as a local variable. An example of a script with arguments is provided below:

#### `arg_example.alias`
```
Alias: arg_example
Command list:
execute as {$player} at @s run tp @s {$x} {$y} {$z}
gamemode {$gamemode} {$player}
```

This command would have the syntax `/arg_example player, x, y, z, gamemode`. If a player named Steve were at 100, 64, 100, `/arg_example Steve, 0, ~, ~-30, survival` would teleport a player named Steve to the coordinate 0, 64, 70 and then set their gamemode to survival.

## Validators and argument validation
Arguments by default are not sanitized nor checked when passed as an input. This can be exploited with certain commands, and we can take a look at the previous example: 

`/execute as {$player} at @s run tp @s {$x} {$y} {$z}`

Note that `player` is not sanitized, so a user could hypothetically run a command like `arg_example @e, ~, -100, ~, survival` which would translate to `execute as @e at @s run tp @s ~ -100 ~`, teleporting every single entity into the void. This is not even considering everything else that could potentially be done in more complex commands like `/data` and including `/execute`. Obviously this is heavily abusable and not ideal, which is why aliases provide basic validation on arguments which prevent the execution of the command if validation failed. Validators are inserted to aliases as commands to be executed, but are not commands in the strictest sense, but rather parsed and executed by the alias interpreter itself. The list of validators and their syntax is as follows:

* `int(arg)` - Checks if the argument provided is an integer
* `float(arg)` - Checks if the argument provided is a float or integer
* `double(arg)` - Checks if the argument provided is a double, float, or integer
* `boolean(arg)` - Checks if the argument provided is either `true` or `false`
* `word(arg)` - Checks if the argument is a string without space
* `letters(arg)` - Checks if the argument is purely alphabetical (a-Z)
* `alphanumeric(arg)` - Checks if the argument is purely alphanumeric (a-Z, 0-9)
* `equals(arg, other1, other2, ..., otherN)` - Checks if the argument matches any of the provided strings exactly
* `ci_equals(arg, other1, other2, ..., otherN)` - Checks if the argument matches any of the provided strings, ignoring case
* `regex(arg, regex)` - Checks if the argument is an exact match for the given regex

An example of an alias with argument validation is provided below:

#### `validator_example.alias`
```
Alias: validator_example
Command list:
letters(player)
float(x)
float(y)
float(z)
equals(gamemode, survival, adventure)
execute as {$player} at @s run tp @s ~{$x} ~{$y} ~{$z}
gamemode {$gamemode} {$player}
```

These checks make sure that the `player` argument is a word containing only letters and numbers, meaning manipulation of `/execute` would no longer be possible. This also makes sure that the previous script can't be used to enter creative mode. **Important note:** validators must use the same separator as the alias itself. In this example the separator is not specified so the default `,` is used, but if the separator were set to something like `|` then the `equals(gamemode, survival, adventure)` would have to be changed to `equals(gamemode|survival|adventure)`.

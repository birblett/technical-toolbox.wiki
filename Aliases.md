Aliases are a tool for server admins and op-level players to create aliases and scripts for automation of simple tasks and are conceptually similar to functions, but with a higher degree of configurability. They also serve as a way to bypass permission level requirements on certain commands. Examples may include creating aliases of `/data` or `/execute`, which can be time consuming or awkward to type out. Aliases may be a single command aliased to a shorter command string or a sequence of commands, and can accept user-defined arguments. If an alias is a script (multiple commands executed sequentially), a command failing will terminate the execution of the script.

***

## Command
The in-game `/alias` command allows for creating, viewing, and modifying aliases in-game, and will read from/save to the `saves/<world>/toolbox_aliases/` directory, meaning every world has its own set of aliases. **Important note:** if modifying alias files instead of modifying them ingame, you MUST use `/alias reload` to have the changes reflected. Additionally, they will be overwritten on world close if this sync is never done.

## Command tree
All of the following subcommands (with the exception of `/alias list`) require op-level permission (4) to use. Note that the alias will not do any validation of the commands.

`/alias`<br/>
&nbsp; &nbsp; ⌞`list` - Lists all aliases the user has permissions to use.<br/>
&nbsp; &nbsp; ⌞`reload` - Reloads all aliases, fully overwriting existing aliases.<br/>
&nbsp; &nbsp; ⌞`save` - Saves all current aliases, each with its own file corresponding to `<alias_name>.alias`.<br/>
&nbsp; &nbsp; ⌞`add <alias> <command>` - Creates a new alias of the specified command.<br/>
&nbsp; &nbsp; ⌞`remove <alias>` - Removes the specified alias if it exists.<br/>
&nbsp; &nbsp; ⌞`compile <alias>` - Manually compiles an alias.<br/>
&nbsp; &nbsp; ⌞`modify <alias>` - Provides info relating to the specified alias if not continued.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`add <command>` - Adds a command to the end of the alias.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`insert <pos> <command>` - Inserts a command at the specified position.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`set <pos> <command>` - Overwrites the command at the specified position.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`remove <pos>` - Removes the command at the specified position. Cannot remove the last line in an alias.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`rename <name>` - Renames an alias to a specified name.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`permission <0-4>` - Sets the required permission level for the command.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`silent <true/false>` - Determines whether the command should provide feedback to the player or not.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; ⌞`argument`<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`add/set <argument>` - `add` creates a new argument, while `set` operates on a new or existing argument.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`int/long/float/double/boolean/word/string` - Creates an argument with the given type. These do not require additional arguments.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`int/long/float/double_range <min>,<max>` - Creates a range-bound argument with the given type. Both a minimum and maximum value are required.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`regex <regex>` - Creates a regex-restricted argument. Inputs must conform to the given regex.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`selection <arg1>,<arg2>,<arg3>, ...` - Creates a selection-bound argument. Inputs need to be one of the provided arguments.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`remove <argument>` - Removes a given argument, if present.<br/>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ⌞`rename <argument> <new_name>` - Renames a given argument, if present.

***

## List of configurable options

This is a relatively detailed description of what each option does. Defaults and accepted values can be found on the [configuration page](https://github.com/birblett/technical-toolbox/wiki/Configuration#alias-command).

* `aliasDefaultPermission` - The default permission level required to execute an alias, if one is not specified. This is 0 by default, but can be overridden on an individual basis.
* `aliasDefaultSilent` - The default state of whether aliases should execute silently or not. This defaults to false, but can be overridden on an individual basis.
* `aliasInstructionLimit` - The maximum number of instructions an alias program can run before stopping automatically. This defaults to 50,000 but can generally be increased without much risk, although there is generally no need for that.
* `aliasMaxRecursionDepth` - The maximum depth of recursive alias calls. This defaults to 500 and setting it higher (or even with a limit of 500!) may result in a stack overflow if not careful.
* `aliasCompileOnModification` - Whether aliases should compile automatically when modified or not. This defaults to `true`; if otherwise, aliases can be recompiled with `/alias compile`.
* `aliasRecycleBinSize` - Sets the size of the per-world alias recycle bin. Alias files whose names do not correspond to an alias will be sent here; going above the size will result in the oldest files getting deleted first. Defaults to 50.

***

## File Structure
Aliases are stored as alias files named `<alias_name>.alias`. Alias files are formatted as follows:

#### `alias_format_example.alias`
```
Alias: <name>
Arguments: <arguments>
Permission: <required permission level>
Silent: <true/false>
Command list:
command1
command2
...
commandN
```

The alias argument is required, as it will determine the name of both the alias and command. The filename is irrelevant, but keep in mind that it will be moved to the recycle bin if different from the name. The permission level and silent field are not required, and will default to their world-specific default values (`0` and `false` respectively) if not specified. These default values can be tweaked via the `/toolbox config` command, under the options `aliasDefaultPermission`, and `aliasDefaultSilent`.

## Compilation and Execution
Adding an alias will by default attempt to compile and register it as a usable command under its name. Commands are not validated for by default; compilation exists to handle control flow. For example, doing `/alias add c gamemode creative` will bind `/c` to `/gamemode creative`. If an alias has multiple commands, commands will be executed sequentially, but halt whenever a command fails to execute. Take the following alias, for example:

#### `alias_example.alias`
```
Alias: alias_example
Command list:
effect give @s regeneration 10
effect give @s strength 10
gamemode crative
effect give @s resistance 10
```

Using `/alias_example` will give the user regeneration and strength for 10 seconds each. However, "creative" is misspelled as "crative"; this causes the script to halt execution there immediately, and the resistance will not be granted.

## Arguments 

Aliases provide arguments as a way to handle user input. Arguments are declared in the `Arguments` section of an alias file, and can be added via `/alias modify`. During serialization, they follow the format `{$arg_name:arg_type|comma_separated_parameters}`. There is no need to specify parameters for types that do not require them; in fact, this will cause compilation to fail. Arguments can be referenced within commands with `{$arg_name}`; when used in the context of commands, it will use strict textual replacement. Below is an example of a simple command utilizing arguments:

#### `echo.alias`
```
Alias: echo
Arguments: {$arg1:string} {$arg2:int_range|0,20}
Command list:
say {$arg1}
say {$arg2}
```

The syntax to execute this alias would be `/echo <string> <number within range 1-20>`. Note that arguments are treated as variables, and can be read from and assigned to.

## Control Flow
Aliases provide keywords to handle control flow during the execution of an alias. All control expressions are indicated to the compiler with `[control_flow_goes_here]`. Below is a list of valid control expressions:

- `[let <varname> = <expression>]` - Assigns a value to a variable. For example, `[let y = x + 1]` will assign the value of `x + 1` to the variable `y`. Note that type is inferred here; if `x` is a string, then it will append `1` to the end of the string, and `y` will be considered a string as well. Attempting anything other adding to a string type will result in a compilation error.
- `[if <expression1> {<|=|>|<=|>=} <expression2>]` - Compares the value of two expressions. For strings, this will look at strict equality, and other comparisons will fail to compile. Numeric comparisons between discrete and floating point values may result in unexpected behavior in the event of rounding errors. This must be followed by an `[elif]`, `[else]`, or `[end]`.
- `[elif <expression1> {<|=|>|<=|>=} <expression2>]` - Functionally the same as `[if]`, but only executes if a previous `[if]` or `[elif]` statement failed. This must be followed by an `[elif]`, `[else]`, or `[end]`.
- `[else]` - Must follow an `[if]` or `[elif]`. Executes if previous conditional check(s) failed.
- `[while <expression1> {<|=|>|<=|>=} <expression2>]` - Loops the block until the next `[end]` within the same depth is found.
- `[end]` - Ends a previous control block. Unclosed control blocks at the end of a program will have implicit `[end]`s.
- `[return <expression>]` - Halts execution and stores a temporary return value in context. This is primarily used to retrieve values from other alias executions. Only one such return value may exist at any point.
- `[fetch {int|long|float|double|string} <varname>]` - Fetches the last return value, casts it to the provided type, and stores it in a variable. Defaults to 0 if no value is present.

Control flow can be used to handle `selection` arguments or to streamline the execution of an alias. Below is an example of using control flow to handle `selection` arguments:

#### `math.alias`
```
Alias: math
Arguments: {$op:selection|add,subtract,multiply,divide,power,root} {$first:double} {$second:double}
Command list:
[let x = 1]
[if op = "add"]
    [let x = first + second]
[elif op = "subtract"]
    [let x = first - second]
[elif op = "multiply"]
    [let x = first * second]
[elif op = "divide"]
    [let x = first / second]
[elif op = "power"]
    [let x = first ^ second]
[elif op = "root"]
    [let x = first ^ (1 / second)]
[end]
[let x = op + " operation on " + first + " and " + second + " equals " + x]
say {$x}
```

This command performs a mathematical operation based on user input on two numbers and prints out the resultant expression. Another example of control flow is the following:
#### `fizzbuzz.alias`
```
Alias: fizzbuzz
Arguments: {$loops:int}
Command list:
[let i = 1]
[while i - 1 < loops]
    [let x = i + " "]
    [if i % 3 = 0]
        [let x = x + "fizz"]
    [end]
    [if i % 5 = 0]
        [let x = x + "buzz"]
    [end]
    say {$x}
    [let i = i + 1]
[end]
```
This is the classic fizzbuzz problem; the argument provided determines the number to iterate up to. String concatenation is used to coerce the variable `x` to a string type.

***

## Notes

- Aliases have a default instruction limit of 50,000 instructions (NOT lines of code) and a maximum of 500 recursive calls. The instruction limit is fairly easily configurable with little consequence, but recursion limits, while configurable, are not recommended to be changed as the memory usage can cause stack overflow exceptions, crashing the game.

- Alias files for the previously used examples can be found [here](https://github.com/birblett/technical-toolbox/tree/1.21/examples/alias).
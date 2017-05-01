# Commands

## Introduction

Commands are integral part of *gash* framework. It's the only way for player to interact with the game. So what is a command?

A command consists of a command body optionally followed by parameters and flags:

```
commandBody [parameter one] [parameter two] [parameter N] [-flag1] [-flag2] [-flagM]
```

 - A command body is a series of characters excluding white-spaces, e.g. `man`. In *gash* framework it is referred as the "name" of the command.
 - A parameter is any series of characters excluding "-" (dash), e.g. `cool framework`.
 - A flag is a series of characters starting with "-" (dash) and excluding white-spaces, e.g. `-game`.

## Creating commands

Creating a command is a two step process: implementing `ICommand` interface and registering it with *gash* framework.

### Implementing `ICommand`

`ICommand` interface gives a full control over the behavior of the command and therefore can seem a little complicated to use. However there are many helper functions to ease creation of a new command.

Let us go through the interface method by method:

1. **`string Name();`**

    This method should return a name - that is a command body - of the command. Recall it can't contain any white-spaces. It is generally advised to only contains "a-z" characters for ease of typing by player. The return value od this function must remain constant once the command was registered, otherwise "bad things can happen™". Note that this method is called very frequently.

2. **`ParsingResult Parse(string line);`**

3. **`AutoCompletionResult AutoComplete(string line);`**

4. **`IEnumerable<BoolFlag> GetFlags();`**

5. **`void PrintManPage();`**

5. **`bool Available();`**

    This method should return whether a command is currently available. Command availability can be dynamic, for example it can depend on the current game state. Unavailable commands are not displayed when built-in "list" command is called, as opposed to the available ones.

### Registering command

Once a class implementing `ICommand` is ready, registering a command is one simple call. Let's use the previous example:

```C#
using Gash;

GConsole.RegisterCommand(new ExampleCommand());
```

It is advised to register all user created commands before starting *gash* framework (`GConsole.Start();`) even if they are not available to the player from the start.

## Built-in commands



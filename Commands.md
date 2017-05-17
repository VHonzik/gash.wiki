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

This method should return a name - that is a command body - of the command. Recall it can't contain any white-spaces. It is generally advised to only contains "a-z" characters for ease of typing by player. The return value of this function must remain constant once the command was registered, otherwise "bad things can happen™". Note that this method is called very frequently.

2. **`ParsingResult Parse(string line);`**

Arguably the most important function, `Parse` serves two purposes: _a)_ defining which line of an input is considered a call of the command and _b)_ executing the actual commands logic.

Every time a player enters a line into the input and presses _Enter_ key, *gash* iterates through all of the registered commands until one of them returns **anything else** than `ParsingResultType.WrongCommand` in the `ParsingResult.Type` or all of the commands were processed and passed `ParsingResultType.WrongCommand`. In the latter case, a message is displayed informing about call of an unknown command.

Apart from the `Type` inside `ParsingResult` structure, other parameters are ignored by *gash* when evaluating command calls. However, they will come to play when using helper functions.

While you could definitely parse the input line yourself, *gash* framework packs many tools to help you out. They can be found in `ParsingHelpers` class as static methods. First thing you should note is that they return `ParsingResult`. So the most primitive command `Parse` function could look like this:

```C#
public ParsingResult Parse(string line)
{
  var result = ParsingHelpers.ParseSimpleCommand(line, this);
  if (result.Type == ParsingResultType.Success)
  {
    // Execute the command logic
  }
  
  return result;
}
```

The above example also highlights the second point of `Parse` function. If you consider the input line as either successful or unsuccessful call to the command, right there is the right time to execute the command logic or print out an error message.

The helper parsing functions do overlap each other and the superset of all of them is `ParseCommand` function. There is a plan to polish this functions and remove all others in future.

Under the hood, *gash* is using  [Sprache](https://github.com/sprache/Sprache), excellent parsing framework. For very very complicated commands, I suggest using that.

3. **`AutoCompletionResult AutoComplete(string line);`**

There is a lot of typing involved in playing a game built in *gash* framework and especially commands can quickly become tiresome. Apart from keeping them short and within "a-z" character range, auto-complete is a crucial feature of *gash*. Once again, while it's ultimately a responsibility of the user, *gash* packs many helper functions.

First, you should get familiar with `AutoCompletionResult` class and particularly `AutoCompletionResultType` enum.

Every time _Tab_ key is pressed, *gash* framework iterates over all registered commands and triggers their `AutoComplete` method and stores the results in an array. Currently, if one command returns result with type of `SuccessOneOption` and all other commands neither return  `SuccessMultipleOptions` nor `SuccessOneOption`, *gash* replaces the current line with the first element of `AutoCompletionResult.Results`.

If command includes parameters, auto-completing them as well is essential. Combining `ParsingHelpers.AutoCompleteCommandBody` with `ParsingHelpers.AutoCompleteString` and `ParsingHelpers.AutoCompleteStringList` should cover most of the basic scenarios.

4. **`IEnumerable<BoolFlag> GetFlags();`**

In order to parse commands using helper parsing functions, *gash* requires to know beforehand all of the possible flags of a command. And that's exactly purpose of this method.

To create `BoolFlag` instances use the public constructor `public BoolFlag(string name, bool defaultValue = false)`.

Commands with no flags should still return valid - but empty - collection of `BoolFlag`s. Note that the values of `BoolFlag` instances are not relevant for the purpose of `GetFlags()`, only the names are used.

5. **`void PrintManPage();`**

This method is called when the built-in "man" command is called and its parameter equals to the result of the `Name()` method of the newly defined command. The purpose is to display manual page describing the command and how to use it. While the exact content of the manual page is up to the user of *gash*, here are some guidelines as to what it should include:

* Introduction informing that what is about to follow is a manual page for a command
* Name of the command, i.e. result of `Name()`
* List of possible version with regards to parameters and flags
* Description including detailed explanation of command's functionality and parameters

Take a look at built-in commands "man" and "list" to see the above in practice. Note that it is not possible to change manual pages of the built-in commands.

Useful header strings for the above bullet points are in order: `Resources.text.ManHeaderIntro`, `Resources.text.ManHeaderName`, `Resources.text.ManHeaderSynopsis` and `Resources.text.ManHeaderDescription`.

6. **`bool Available();`**

This method should return whether a command is currently available. Command availability can be dynamic, for example it can depend on the current game state. Unavailable commands are not displayed when built-in "list" command is called, as opposed to the available ones.

### Registering command

Once a class implementing `ICommand` is ready, registering a command is one simple call. Suppose we called the class `ExampleCommand`:

```C#
using Gash;

GConsole.RegisterCommand(new ExampleCommand());
```

It is advised to register all user-created commands before starting *gash* framework (`GConsole.Start();`) even if they are not available to the player from the start.

## Built-in commands

As was already mentioned in the previous section, *gash* comes with two built-in commands. There are several reasons for their existence:
* They are essential for the kind of gameplay *gash* is aiming for. If player knew just about those two commands, he should be able to figure out everything else from just calling them.
* Their functionality is so heavily intertwined with other commands, that it makes sense to include them in `ICommand` interface. E.g. `ICommand.Available` and `ICommand.PrintManPage`.
* They can serve as an examples for implementing new commands.

### man

Inspired by famous type of software documentation in Unix world, *man* command displays "manual pages" of commands. In this case "manual page" is a few lines of text describing how to use a command and what does it do. Since commands are the only way of player interacting with *gash* framework, the idea is that if player knows how to use all of the commands, she/he pretty much knows how to play the game.

Users interact with *man* command by implementing `ICommand.PrintManPage` method. You can read more on that in the previous section.

### list

Second command, *list* is pretty straightforward. It lists all of the currently available commands. It is a very simple command without any parameters and/or flags so it is a good starting point for learning how to implement commands.

Users interact with *list* command by implementing `ICommand.Available` method. You can read more on that in the previous section.

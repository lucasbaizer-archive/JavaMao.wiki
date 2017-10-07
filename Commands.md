# What are Commands?
Commands in MSL are predefined native instructions which act similar to functions. Commands are used for a wide variety of things. Users cannot define commands-- they are built-in to the language and are specifically looked for by the interpreter.

A command can be defined as any statement which begins with a _command keyword_. Commands are simply run by their command keyword being referenced. They sometimes have a parameter after the command keyword, separated by a space. There are set of predefined command keywords in MSL. Below are descriptions of each command.

# Syntax
Some examples of command calls could be like this:
```
//start of MSL script

Event::CardPlaced {
  //if the statement is evaluated to true
  if(someFunctionWhichReturnsABoolean() == true) {
    //exit the program
    exit
  }

  //penalize the player with the reason "You're not very good."
  penalize "You're not very good."
}

//end of MSL script
```

## Break
The `break` command is used to exit loops. You can learn more about it on the [loops wiki page](https://github.com/TitaniumSapphire/JavaMao/wiki/Loops).

## Exit
The `exit` command is used to safely end all future execution of the program after the command was called, i.e. no code after an `exit` command is ran will exectute.

## Function
The `function` command is used to declare a new function. For more information, see the [functions wiki page](https://github.com/TitaniumSapphire/JavaMao/wiki/Functions).

## Penalize
The `penalize` command is used to give the player that triggered the Event which the penalize command is in a card. The penalize command takes one argument, which is a `String` value that represents the reason the player was penalized. To prevent a player being penalized multiple times for breaking a rule, this command implicitly calls the `exit` command after the player is penalized, i.e. execution will stop after the penalize command is run.

## Return
The `return` command is within a function used to exit the function call and optionally return a value to the function. As such, this command can either take no arguments or one argument. For more information on the return command, please look at the [functions wiki page](https://github.com/TitaniumSapphire/JavaMao/wiki/Functions).

## Var and Const
The `var` and `const` commands are used to declare variables and set their starting values. For more information on these commands, see the [variables wiki page](https://github.com/TitaniumSapphire/JavaMao/wiki/Variables).

## Other Commands
There are some other commands, such as `if` and `for`. These are logical operations, and are not black and white. For more information on them, see the [logical statements](https://github.com/TitaniumSapphire/JavaMao/wiki/Logical-Statements) and the [loops](https://github.com/TitaniumSapphire/JavaMao/wiki/Loops) wiki pages.

# Interpreting Commands
Commands are found at compile-time and references to them are made in the post-interpretation Java code. A _reference_ to their value is made as well. At runtime, when the command is execute, the object pointed to by the reference is obtained.
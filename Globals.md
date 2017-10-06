# What are Globals?
Globals (or global statements) in MSL are a way to declare variables and functions so that they are applied to every context throughout an MSL rule script. This means that, no matter where the variable is referenced, it is guaranteed to exist.

# Syntax
Declaring global statements is quite easy-- simply put your variable or method declaration _before all events_ in your MSL file, and add the `global` command keyword before it. Some examples of declaring a global variables could be look this:
```
//start of MSL script

global var myGlobalMutable = 1
global const myGlobalConstant = "some constant String value"

//event declarations after here...

//end of MSL script
```
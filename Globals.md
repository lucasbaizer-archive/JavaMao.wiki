# What are Globals?
Globals (or global statements) in MSL are a way to declare variables and functions so that they are applied to every context throughout an MSL rule script. This means that, no matter where the variable is referenced, it is guaranteed to exist.

# Syntax
Declaring global statements is quite easy-- simply put your variable or function declaration _before all events_ in your MSL file, and add the `global` command keyword before it. Some examples of declaring a global variables could be look this:
```
//start of MSL script

//declares a mutable variable myGlobalMutable which can be referenced anywhere
global var myGlobalMutable = 1

//declares a constant variable myGlobalConstant which can be referenced anywhere
global const myGlobalConstant = "some constant String value"

//event declarations go after here...

//end of MSL script
```

The syntax of declaring global functions follows the same pattern:

```
//start of MSL script

//declares a global function myFunc which can be called anywhere
global function myFunc(x, y) {
  //function code here, maybe a return statement
}

//event declarations go after here...

//end of MSL script
```

# Interpreting Globals
At compile-time, global statements are copied into the start of each Event subscription block. This means that each global variable and function is really just defined for each Event subscription. There is no extra runtime configuration done by the MSL interpreter for globals, as they are very simply implemented.
# What are Variables?
Variables in MSL perform the same function as variables in any other programming language- they store information which can be referenced elsewhere in code. Variables in MSL do not have a type, and as such can be assigned values of differing types.

There are two types of variables in MSL:
* Mutable variables: Mutable variables are signified by the command keyword `var`. When declared, do not need a value specified. Their value defaults to `null` if value is not specified at declaration. After their declaration, their values can be changed.
* Constant variables: Constant variables and signified by the command keyword `const`. When declared, require a value to be specified. Although their value can be explicit set to null when they are declared, they do not have a default value if none is specified. Their values cannot be changed after they are declared.

# Syntax
Variables can be declared anywhere within an [Event subscription](https://github.com/TitaniumSapphire/JavaMao/wiki/Events), or any of its parts ([global variables](https://github.com/TitaniumSapphire/JavaMao/wiki/Globals) can be declared outside of an event).

An example of mutable variable declaration and usage could be like this:
```
//start of MSL script

Event::CardPlaced {
  //declaring a mutable variable with an unspecified value
  var x

  //declaring a mutable variable with a specified starting value
  var y = 1

  //prints "null"
  println(x)

  //setting the value of a mutable variable
  x = "some String value"

  //prints "some String value"
  println(x)

  //prints "1"
  println(y)

  y = "a String value, which is a different type from the original Integer value"
  
  //prints "a String value, which is a different type from the original Integer value"
  println(y)
}

//end of MSL script
```

The above script includes examples of most important aspects of variables.

An example of constant variable declaration and usage could be like this:
```
//start of MSL script

Event::CardPlaced {
  //declaring a constant variable with a (required) specified starting value
  const x = 5

  //declaring a constant variable with null as its value
  const y = null

  //prints "5"
  println(x)

  //prints "null"
  println(y)
}

//end of MSL script
```

# Interpreting Variables
At compile-time, variables are assigned to code blocks. Code blocks within the block that the variable was defined in can reference the variable, but blocks outside the one that the variable was declared in can not. Variable references are resolved at compile-time, but setting their values (including their values at declaration) are resolved at runtime. This includes constant variables: constant variable values are resolved at runtime as well. This allows constant variables to call runtime functions in order to set their values.
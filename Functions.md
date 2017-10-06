# What are Functions?
Functions in MSL are near identically to functions (or methods) in other programming languages. They are tasks which can take in a certain amount of inputs and the return either no or one output. There are some key features about function in MSL that differ from other lanugages:
* Because types are resolved at runtime, functions do not have a specific return type.
* This also means that parameters do not have a specific type either. To ensure that parameters are of the right type, you can use the [typeof](https://github.com/TitaniumSapphire/JavaMao/wiki/Predefined-Functions:-Global-Namespace) function.
* If a `return` command is not called within the function, then `null` will be returned as the default.

# Syntax
## Calling Functions
Calling functions in MSL is very similar to calling functions in many other programming languages. The name is the method is typed, with a pair of parentheses after it which contain the parameters, each separated by a comma. Functions can be called within any code block (Events, if statements, for loops, variable declarations, etc).

Some examples of calling functions could be like this:
```
todo
```

## Declaring Functions
Functions can be declared anywhere within a code block, but it is much more common to declare methods in the [global scope](https://github.com/TitaniumSapphire/JavaMao/wiki/Globals). This is because functions must be defined before they can be referenced, so defining variables within the global scope allows functions to reference each other without throwing an error at compile-time.

An example of an in-block function declaration could be like this:
```
//start of MSL script

Event::CardPlaced {
  //declared a function called x which takes to parameters, y and z, and returns the product of the two
  function x(y, z) {
    return Math::mult(y, z)
  }

  //prints "4"
  println(x(2, 2))

  //declared a constant and sets its value to the product of 4 and 4 (a mutable variable would work just as well)
  const myConst = x(4, 4)
  
  //prints "16"
  println(myConst)
}

//end of MSL script
```
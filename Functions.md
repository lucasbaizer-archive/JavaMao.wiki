# What are Functions?
Functions in MSL are near identically to functions (or methods) in other programming languages. They are tasks which can take in a certain amount of inputs and the return either no or one output. There are some key features about function in MSL that differ from other lanugages:
* Because types are resolved at runtime, functions do not have a specific return type.
* This also means that parameters do not have a specific type either. To ensure that parameters are of the right type, you can use the [typeof](https://github.com/TitaniumSapphire/JavaMao/wiki/Predefined-Functions:-Global-Namespace) function.
* If a `return` [command](https://github.com/TitaniumSapphire/JavaMao/wiki/Commands) is not called within the function, then `null` will be returned as the default.
* Methods do not currently support overloading.

# Syntax
## Calling Functions
Calling functions in MSL is very similar to calling functions in many other programming languages. The name is the method is typed, with a pair of parentheses after it which contain the parameters, each separated by a comma. Functions can be called within any code block (Events, if statements, for loops, variable declarations, etc).

Some examples of calling functions could be like this:
```
//start of MSL script

Event::CardPlaced {
  //calls the doSomething method, with no parameters
  doSomething()

  //calls the doSomethingElse method with 2 parameters
  doSomethingElse("a string", 1337)

  //calls the getSomething method with 1 parameter, and saves its value
  var theReturnedValue = getSomething("some string")
  
  //prints what the function call returned
  println(theReturnedValue)
}

//end of MSL script
```

## Declaring Functions
Functions can be declared anywhere within a code block, but it is much more common to declare methods in the [global scope](https://github.com/TitaniumSapphire/JavaMao/wiki/Globals). This is because functions must be defined before they can be referenced, so defining variables within the global scope allows functions to reference each other without throwing an error at compile-time.

When declaring a function, you can use the `return` command to exit the function execution and return an optional value. This means that, if the return command is used within a method, no code after the return command is run will execute. You can specify a value to return by simply adding a value after the return keyword, i.e. `return myValue`. See the example for a more in-depth example of using the return command.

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

# Interpreting Functions
At compile-time, functions declarations are assigned to code blocks. When an Event is compiled, all [pre-defined MSL functions](https://github.com/TitaniumSapphire/JavaMao/wiki/Predefined-Functions) are assigned to that block. All code within a function is compiled at compile-time as well. Variables defined within a function and the function's parameters are assigned to the function's code block.
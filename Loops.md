# What are Loops?
Loops are control flow systems used to repeatedly run code for a certain set of given parameters. The two types of loops in MSL are `for` loops and `while` loops, which have different syntax but run identically to Java loops. `for` loops are used to iterate over a value and change that value for each iteration, whereas `while` loops are used to continuously run code while a given boolean expression is true.

# Syntax
## For Loops
For loops begin with a parameter, which is either a reference to an existing variable, setting a value to an existing variable, or declaring and setting a value to an existing variable. This is followed by the `->` operator, called the `goes to` operator. After the `->`, the value which the variable ends at is specified. Each iteration of the loop, `1` is added to the variable.

Here are three equivalent for loops:

```
//start of MSL script

Event::CardPlaced {
  var x = 0
  for(x -> 10) {
    println(x)
  }

  var x
  for(x = 0 -> 10) {
    println(x)
  }

  for(var x = 0 -> 10) {
     println(x)
  }
}

//end of MSL script
```

Each one of the loops will print the numbers 0-9 inclusively.

## While Loops
While loops simply are given a boolean expression or value. For example,

```
//start of MSL script

Event::CardPlaced {
  var x = 0
  while(x < 10) {
    println(x)
    x = Math::sum(x, 1)
  }
}

//end of MSL script
```

This prints 0-9 inclusively.

# Interpreting Loops
Loops are interpreted as any other normal code block. At runtime, the subblocks of the loop are ran using the loop's Java counterpart.
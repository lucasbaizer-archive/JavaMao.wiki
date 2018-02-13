# Global Function Namespace
The global namespace contains [functions](https://github.com/TitaniumSapphire/JavaMao/wiki/Functions) which are general-purpose and used often enough that it would be annoying to the programmer to keep having a explicitly reference a namespace. As such, no namespace must be referenced when calling a global namespace function.

# Functions

[#]() **face**(_Card_) returns _Face_

The **face**(_Card_) function returns the _Face_ of a given card, i.e. `SEVEN`, `QUEEN`, etc.

[#]() **suit**(_Card_) returns _Suit_

The **suit**(_Card_) function returns the _Suit_ of a given card, i.e. `CLUBS`, `DIAMONDS`.

[#]() **below**(_Integer_) returns _Card_

The **below**(_Integer_) function returns the card which is _x_ cards below the currently played card, where _x_ is the parameter to the function. This means that `below(0)` returns the current card, `below(1)` returns the card below the current card, and so on. If the parameter supplied is larger than the size of the amount of cards played, then the bottom most card is returned.

[#]() **println**(_String_) returns _null_

The **println**(_String_) function prints out the given parameter with a newline appended to the end to the standard out. This is useful for debugging complicated rules.

[#]() **typeof**(_any_) returns _string_

The **typeof**(_any_) function returns the class name of the object that was passed to it. For example, `typeof(below(1))` would return the string `Card`.
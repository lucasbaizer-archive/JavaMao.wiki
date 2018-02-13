# Math Function Namespace
The `Math` namespace contains functions which are used to perform mathematical functions on numbers. These functions include elementary math functions (add, subtract, etc), logarithmic and exponential functions, trigonometry functions, and a few others.

# Functions
[#]() Math::**sum**(_Number_, _Number_) returns _Number_

The Math::**sum**(_Number_, _Number_) function returns a _Number_ which is equivalent to the sum of the two parameters.

[#]() Math::**diff**(_Number_, _Number_) returns _Number_

The Math::**diff**(_Number_, _Number_) function returns a _Number_ which is equivalent to the difference of the two parameters.

[#]() Math::**mult**(_Number_, _Number_) returns _Number_

The Math::**mult**(_Number_, _Number_) function returns a _Number_ which is equivalent to the product of the two parameters.

[#]() Math::**div**(_Number_, _Number_) returns _Number_

The Math::**div**(_Number_, _Number_) function returns a _Number_ which is equivalent to the dividend of the two parameters.

[#]() Math::**random**() returns _Number_

The Math::**random**() function returns a decimal _Number_ with 64-bit precision as defined by IEEE 754. This number has a value between 0 and 1 inclusively.

[#]() Math::**pow**(_Number_, _Number_) returns _Number_

The Math::**pow**(_Number_, _Number_) function returns a decimal _Number_ which is the mathematical result of the first parameter to the power of the second parameter. Calculating 4<sup>2</sup> using the **pow** function would be represented as `var result = Math::pow(4, 2)`.

[#]() Math::**sqrt**(_Number_) returns _Number_

The Math::**random**() function returns a decimal _Number_ which is equivalent to the square root of the parameter.

[#]() Math::**abs**(_Number_) returns _Number_

The Math::**abs**(_Number_) function returns a decimal _Number_ which is equivalent to the absolute value of the parameter.

[#]() Math::**max**(_Number_, _Number_) returns _Number_

The Math::**max**(_Number_, _Number_) function returns a decimal _Number_ which is the result of the mathematical maximum function of the two parameters. This can be defined as the value which is the greatest between the two numbers, i.e. the maximum of 2 and 4 would be 4 because 4 is a greater quantity than 2.

[#]() Math::**min**(_Number_, _Number_) returns _Number_

The Math::**min**(_Number_, _Number_) function returns a decimal _Number_ which is the result of the mathematical minumum function of the two parameters. This can be defined as the value which is the least between the two numbers, i.e. the minimum of 2 and 4 would be 2 because 2 is a lesser quantity than 4.

[#]() Math::**sin**(_Number_) returns _Number_

The Math::**sin**(_Number_) function returns a decimal _Number_ which is the result of the mathematical sine function of the parameter. The input parameter should be represented in radians.

[#]() Math::**cos**(_Number_) returns _Number_

The Math::**cos**(_Number_) function returns a decimal _Number_ which is the result of the mathematical cosine function of the parameter. The input parameter should be represented in radians.

[#]() Math::**tan**(_Number_) returns _Number_

The Math::**tan**(_Number_) function returns a decimal _Number_ which is the result of the mathematical tangent function of the parameter. The input parameter should be represented in radians.

[#]() Math::**asin**(_Number_) returns _Number_

The Math::**asin**(_Number_) function returns a decimal _Number_ which is the result of the arcsine function of the parameter. The input parameter should be represented in radians.

[#]() Math::**acos**(_Number_) returns _Number_

The Math::**acos**(_Number_) function returns a decimal _Number_ which is the result of the arccosine function of the parameter. The input parameter should be represented in radians.

[#]() Math::**atan**(_Number_) returns _Number_

The Math::**atan**(_Number_) function returns a decimal _Number_ which is the result of the arctangent function of the parameter. The input parameter should be represented in radians.

[#]() Math::**toDegrees**(_Number_) returns _Number_

The Math::**toDegrees**(_Number_) function returns a decimal _Number_ which is the amount of degrees represented by the parameter, which should be given in the form of radians.

[#]() Math::**toRadians**(_Number_) returns _Number_

The Math::**toRadians**(_Number_) function returns a decimal _Number_ which is the amount of radians represented by the parameter, which should be given in the form of degrees.

[#]() Math::**floor**(_Number_) returns _Number_

The Math::**floor**(_Number_) function returns an integer _Number_ which is equivalent to the truncated result of the input parameter.

[#]() Math::**ceil**(_Number_) returns _Number_

The Math::**ceil**(_Number_) (ceiling) function returns an integer _Number_ which is equivalent to the next greatest whole number to the parameter, unless the parameter is a whole number, in which case itself is returned.

[#]() Math::**round**(_Number_) returns _Number_

The Math::**round**(_Number_) function returns an integer _Number_ which is equivalent to the nearest whole number to the parameter. This can be more simply defined as if the first digit after the mantissa is greater than or equal to five, then the result is the `ceil` of the parameter, but otherwise, if the first digit after the mantissa is less than five, then the result is the `floor` of the parameter.

[#]() Math::**log**(_Number_) returns _Number_

The Math::**log**(_Number_) function returns an integer _Number_ which is equivalent to the mathematical logarithm of the parameter with base _e_, where _e_ is [Euler's number](https://en.wikipedia.org/wiki/E_(mathematical_constant)).

[#]() Math::**log10**(_Number_) returns _Number_

The Math::**log10**(_Number_) function returns an integer _Number_ which is equivalent to the mathematical logarithm of the parameter with base 10.
# Ciphers/Math Utilities
## nabbit.add(augend, addend): Number
* `augend` (`Number`) - The first number in an addition.
* `addend` (`Number`) - addend The second number in an addition.

Add two numbers together
```js
nabbit.add( 8, 5 )
// => 15
```

## nabbit.ceil(number, precision): Number
* `number` (`Number`) - The number to round up
* `precision` (`Number`) - The precision to round up to

Computes `number` rounded up to `precision`. (Round up: the smallest integer greater than or equal to a given number.)
```js
nabbit.ceil( 4.007 )
// => 5
nabbit.ceil( 6.005, 2 )
// => 6.01
nabbit.ceil( 6040, -2 )
// => 6100
```

## nabbit.divide(dividend, divisor): Number
* `dividend` (`Number`) - The first number in a division
* `divisor` (`Number`) - The second number in a division

Divide two numbers
```js
nabbit.divide( 8, 4 )
// => 2
```

## nabbit.meanBy(array, iteratee): Number
* `array` (`Array`) - The array to iterate over
* `iteratee` (`Function`) - The iteratee invoked per element

This method is like `mean` except that it accepts `iteratee` which is
invoked for each element in `array` to generate the value to be averaged.
The iteratee is invoked with one argument: (value).
```js
const arr = [ { 'a': 1 }, { 'a': 9 }, { 'a': 4 } ]
nabbit.meanBy( arr, ( { a } ) => a ).toFixed( 2 )
// => 4.66
 ```
 
## nabbit.multiply(multiplier, multiplicand): Number
* `multiplier` (`Number`) - The first number in a multiplication
* `multiplicand` (`Number`) - The second number in a multiplication.
 
Multiply two numbers.
```js
nabbit.multiply( 8, 5 )
// => 40
```

## nabbit.substract(minuend, subtrahend)
* `minuend` (`Number`) - The first number in a subtraction
* `subtrahend` (`Number`) - The second number in a subtraction

Substract 2 numbers
```js
nabbit.subtract( 8, 4 )
// => 4
```

## nabbit.number(minx, max): Number
* `min` (`Number`) - The minimum float
* `max` (`Number`) - The maximum possible float

Generate a random number within the range of `min` and `max`
```js
nabbit.number( 0, 10 )
// => 7
```

## nabbit.float(min, max): Number
* `min` (`Number`) - The minimum number
* `max` (`Number`) - The maximum possible number

Generate a random float within the range of `min` and `max`
```js
nabbit.float( 0, 0.5 ).toFixed( 2 )
// => 0.31
```

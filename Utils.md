# Utilities

## nabbit.globalize(specific, string, array, object, ciphers, lang, utils, consts): void
* `specific` (`Boolean`) - Put every function inside of a object called `nabbit`
* `string` (`Object`) - The object to globalize all nabbit's string functions with
* `array` (`Object`) - The object to globalize all nabbit's array functions with
* `object` (`Object`) - The object to globalize all nabbit's object functions with
* `ciphers` (`Object`) - The object to globalize all nabbit's cipher functions with
* `lang` (`Object`) - The object to globalize all nabbit's lang functions with
* `utils` (`Object`) - The object to globalize all nabbit's utility functions with
* `consts` (`Object`) - The object to globalize all nabbit's constants with

Globalize most of nabbit's functions, defaults to `true`, `String`, `Array`, `Object`, `Number`, `process`, `process` and `undefined`.
```js
this.nab = {};
globalize( true, this.nab, this.nab, this.nab, this.nab, this.nab, this.nab )
// => Globalize all functions to `this.nab`
```

## nabbit.type(val): Number
* `val` (`*`) - The value to check for

Return the type of `val` in an integer
```js
nabbit.type( [ 1, 2 ] )
// => 5
```
### All current types
```js
nabbit.types = {
  'string'   : 0,
  'symbol'   : 1,
  'object'   : 2,
  'boolean'  : 3,
  'function' : 4,
  'array'    : 5,
  'float'    : 6,
  'symbol'   : 7,
  'integer'  : 8,
  'NULL'     : 9,
  'undefined': 10
};
```
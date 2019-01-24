# Language Utilities

## nabbit.isSymbol(val): Boolean
* `val` (`*`) - The value to check

Check if `val` is classified as  a `Symbol`
```js
nabbit.isSymbol( Symbol.iterator )
// => true

nabbit.isSymbol( 'abcd' )
// => false
```
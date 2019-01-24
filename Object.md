# Object Utilities

## nabbit.valKey(obj, val): String
* `obj` (`Object`) - The object to filter through
* `val` (`*`) - The value to search for

Return the first found match with the `key` of `val`
```js
nabbit.valKey( { 1: 2, 3: 2, 4: 1 }, 2 )
// => '1'
```
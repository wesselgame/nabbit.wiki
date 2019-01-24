# Array Utilities
## nabbit.chunk(array, length): Array
* `array` (`Array`) - The array to chunk down
* `Length` (`Number`) - The maximum length of every chunk

Splits an array into multiple array specified with the `size` argument
If `array` can't be split evenly, the final chunk will be the remaining elements
```js
nabbit.chunk([ 'a', 'b', 'c', 'd' ], 2)
// => [[ 'a', 'b' ], [ 'c', 'd' ]]
 
nabbit.chunk([ 'a', 'b', 'c', 'd' ], 3)
// => [[ 'a', 'b', 'c' ], [ 'd' ]]
```

## nabbit.list(array, splitter, conj): String
* `array` (`Array`) - The array to list
* `splitter` (`String`) - The splitter between every element
* `conj` (`String`) - The last splitter

Join an array together with a custom `splitter` and a `conjoin` at the end
```js
nabbit.list( [ 1, 2, 3 ], ', ', 'and' )
// => 1, 2 and 3
```

## nabbit.scramble(array): Array
* `array` (`Array`) - The array to scramble

Rerearrange every entry in `array` to a random position
```js
nabbit.scramble([ 1, 2, 3 ])
// => [ 3, 1, 2 ]

nabbit.scramble( 'Hello'.split( '' ) ).join( '' )
// => elHlo
```

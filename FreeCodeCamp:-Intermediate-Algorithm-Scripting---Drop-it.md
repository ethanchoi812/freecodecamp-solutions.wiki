# Drop it
## Description
Drop the elements of an array (first argument), starting from the front, until the predicate (second argument) returns `true`.

The second argument, `func`, is a function you'll use to test the first elements of the array to decide if you should drop it or not.

Return the rest of the array, otherwise return an empty array.

Remember to use Read-Search-Ask if you get stuck.

Try to pair program.

Write your own code.

Here are some helpful links:

[Arguments object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/arguments)

[Array.prototype.shift()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)

[Array.prototype.slice()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

## Hints
1. Filter elements that fulfil conditions of `func`
2. Determine the original position of the first filtered element in the original array. 
3. Create a new array from the original array, starting with the first element that fulfil `func`.

## Solution
   `function dropElements(arr, func) {`
   `// Drop them elements.`

     `var result = [];`

     `var filtered = arr.filter(func);`

     `var a = arr.indexOf(filtered[0]);`

     `if (a !== -1){`

        `result = arr.slice(a);`
  
     `} else{`

       `result = [];`

     `}`

     `return result;`

   `}`

`dropElements([1, 2, 3, 4], function(n) {return n > 5;});`
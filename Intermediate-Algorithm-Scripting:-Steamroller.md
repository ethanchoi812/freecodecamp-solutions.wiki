#Description
Flatten a nested array. You must account for varying levels of nesting.

Remember to use Read-Search-Ask if you get stuck. Try to pair program. Write your own code.

Here are some helpful links:

[Array.isArray()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)

# Hints
1. Loop thru `arr` to see if items are array.
2. Push non-array items into a new array variable.
3. If is (nested) array, loop thru nested array to see if items are array.
4. Push non-array items into a new array variable.
5. Repeat.

#Solution
    function steamrollArray(arr) {
      var result=[];

      for (var i=0; i<arr.length; i++){
        if(!Array.isArray(arr[i])){
          result.push(arr[i]);
        } else {
      
          for(var j=0; j<arr[i].length; j++){
             if(!Array.isArray(arr[i][j])){
          result.push(arr[i][j]);
          } else {
        
            for(var k=0; k<arr[i][j].length; k++){
             if(!Array.isArray(arr[i][j][k])){
          result.push(arr[i][j][k]);
            } else {
          
              for(var l=0; l<arr[i][j][k].length; l++) {
                if(!Array.isArray(arr[i][j][k][l])){
                  result.push(arr[i][j][k][l]);
                 }
               }
             }
           }
         } 
       }
      }
    
       } return result;
    }
    steamrollArray([1, [2], [3, [[4]]]]);
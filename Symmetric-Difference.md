## Challenge description
Create a function that takes two or more arrays and returns an array of the `symmetric difference` (`△` or `⊕`) of the provided arrays.

Given two sets (for example set `A = {1, 2, 3}` and set `B = {2, 3, 4}`), the mathematical term "symmetric difference" of two sets is the set of elements which are in either of the two sets, but not in both (`A △ B = C = {1, 4}`). For every additional symmetric difference you take (say on a set `D = {2, 3}`), you should get the set with elements which are in either of the two the sets but not both (`C △ D = {1, 4} △ {2, 3} = {1, 2, 3, 4}`).

Remember to use Read-Search-Ask if you get stuck. Try to pair program. Write your own code.

##Helpful links
[Array.prototype.reduce()](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)

[Symmetric Difference](https://www.youtube.com/watch?v=PxffSUQRkG4)

[Arguments objects](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/arguments)

##Hints
1. Convert the arguments into arrays.
2. Create a function for each of the arrays: if a number occurs more than once, remove the repeats.
3. Create a function to be used after one array is combined with the next: if a number occurs more than once, remove all occurrences.

## Solution
    function sym(args) {
      //create array from arguments
      var arrs = Array.prototype.slice.call(arguments);
 
      var result = arrs.reduce(function(a, b){
    
      //function to remove repeat duplicate element from each arg
      function removeDup(arr){
          for(var i=0; i<arr.length; i++){
            if(arr[i] === arr[i+1]){
              arr.splice(i, 1);
              removeDup(arr);
              }   
            } return arr;    
           }
    
    //function to be used after arrays are combined
    function removeBoth(newArr){
      for(var j=0; j<newArr.length; j++){
        if(newArr[j] === newArr[j+1]){
          n.splice(j, 2);
          removeBoth(newArr);
          }
        } return newArr;
      }
    
    removeDup(a);
    removeDup(b);
    var c = a.concat(b);
    
    //sort to allow the function to compare elements next to each other
    c.sort();
    removeBoth(c);
    return c;
    
    }, []);  
  

      return result;  
      }

      sym([3, 3, 3, 2, 5], [2, 1, 5, 7], [3, 4, 6, 6], [1, 2, 3]);
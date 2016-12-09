##Challenge

Create a function that sums two arguments together. If only one argument is provided, then return a function that expects one argument and returns the sum.

For example, `addTogether(2, 3)` should return `5`, and `addTogether(2)` should return a function.

Calling this returned function with a single argument will then return the sum:

`var sumTwoAnd = addTogether(2)`;

`sumTwoAnd(3) returns 5.`

If either argument isn't a valid number, return undefined.

Remember to use Read-Search-Ask if you get stuck. Try to pair program. Write your own code.

##Helpful links:

[Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)

[Arguments object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/arguments)

[typeof](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof)

##Hints
1. Check if arguments are numbers.
2. If there are two arguments, add together.
3. If one argument, create a function that require another argument.
##Solution

            function addTogether() {
              var a = arguments[0]; var b = arguments[1];  
   
               //if two argument and both are numbers
              if(arguments.length===2 && typeof(a)==='number' && typeof(b)==='number'){

              //sum two arguments
                return a + b;
    
             //if one argument and is number
             } else if(arguments.length===1 && typeof(a)==='number'){
               var c;
               c = function(d){

              //check if new argument is number
              while(typeof(d)==='number'){
                 return a + d;
                }
              };
               return c;
              } else 
    
             return undefined;
            }

            addTogether(2, 3);


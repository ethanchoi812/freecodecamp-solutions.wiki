## Challenge Description

Check if the predicate (second argument) is truthy on all elements of a collection (first argument).

Remember, you can access object properties through either dot notation or [] notation.

Remember to use Read-Search-Ask if you get stuck. Try to pair program. Write your own code.

##Hints
1. Create function to check if items contain pre in the collection.
2. Check if both key and value exist.

##Useful link
http://clubmate.fi/javascript-manipulating-objects-with-object-keys/

##Solution

      function truthCheck(collection, pre) {
  
     //create function to check for pre
     function check(n){
       return n.indexOf(pre) !==-1;
     }
  
     var arr=[];
  
     for(var i=0; i<collection.length; i++){
      //check if all keys (ie, collection) has object (pre).
     //return false if collection does not have pre.
      if(!collection[i][pre]){
        return false;
     
      } else
       //create arr for checking
      arr.push(Object.keys(collection[i]));
  
     } 
       //do the check
     if (arr.every(check)){
       return true;
     } else{
       return false;
     } 
     }

      truthCheck([{"user": "Tinky-Winky", "sex": "male"}, {"user": "Dipsy", "sex": "male"}, {"user": "Laa-Laa", "sex": "female"}, {"user": "Po", "sex": "female"}], "sex");

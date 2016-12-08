## The Challenge
Return an English translated sentence of the passed binary string.

The binary string will be space separated.

Remember to use Read-Search-Ask if you get stuck. Try to pair program. Write your own code.

Here are some helpful links:

[String.prototype.charCodeAt()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/charCodeAt)

[String.fromCharCode()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/fromCharCode)

##Hints
1. To convert binary to English letters, convert binary to decimals (unicode) first (see this [link](http://www.w3schools.com/charsets/ref_utf_basic_latin.asp)) Understand the mathematical formula for converting binary to decimals. See this [link](http://www.wikihow.com/Convert-from-Binary-to-Decimal).
2. Split binary string to 8-number string.
3. Create a function that converts the binary strings to decimals which gives the code reference.
4. Convert string from decimal code.

##Solution

    function binaryAgent(str) {
      var pTwo = [128, 64, 32, 16, 8, 4, 2, 1];
      var newStr = str.split(" ");
  
      function convert(n){
        var res=0;
        for(var i=0; i<8; i++){    
          res += (n[i]*pTwo[i]);    
        } return res;
      }
  
      var charArr =[];
      for(var j=0; j<newStr.length; j++){
        charArr.push(String.fromCharCode(convert(newStr[j]))); 
      } return charArr.join("");
    }

    binaryAgent("01000001 01110010 01100101 01101110 00100111 01110100 00100000 01100010 01101111 01101110 01100110 01101001 01110010 01100101 01110011 00100000 01100110 01110101 01101110 00100001 00111111");
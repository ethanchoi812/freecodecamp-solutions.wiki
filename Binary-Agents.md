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
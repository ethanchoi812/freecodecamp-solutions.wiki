#Challenge

Return `true` if the passed string is a valid US phone number.

The user may fill out the form field any way they choose as long as it is a valid US number. The following are examples of valid formats for US numbers (refer to the tests below for other variants):

     555-555-5555
     (555)555-5555
     (555) 555-5555
     555 555 5555
     5555555555
     1 555 555 5555

For this challenge you will be presented with a string such as `800-692-7753` or `8oo-six427676;laskdjf`. Your job is to validate or reject the US phone number based on any combination of the formats provided above. The area code is required. If the country code is provided, you must confirm that the country code is 1. Return true if the string is a valid US phone number; otherwise return false.

Remember to use Read-Search-Ask if you get stuck. Try to pair program. Write your own code.

#Helpful links:
[RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)

[Regexr](http://regexr.com/) - experiment and generate regex with live preview

[search()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/search)

[match()](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/String/match)

[If else statements](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else)
#Hints
1. List out the conditions that string has to be tested for before it can be `true`.
2. Understand the methods of testing that you are using, especially data type of the result that the test returns, so as to set the if(x===y) statements properly! For instance, there is str[0] !== 1 is different (and incorrect, based on the challenge) from str[0] !== "1".

#Solution
    function telephoneCheck(str) {
        var digits = str.replace(/\D/g, "");

        //string containing characters that are not digits, brackets, whitespaces and dashes to return false
      if (str.match(/[^0-9-() ]/g)) {
          return false;
    
      } else
       // test if length of digits to be 10 or 11
         if (digits.length < 10 || digits.length > 11){ 
           return false; 
     
        } else 
       //for 11 numbers, test if 1st digit is  1
          if (digits.length === 11 && str[0] !== "1"){
           return false;
    
        } else 
         // if there are brackets, brackets to be complete with 3 digits between them
         if (str.search(/\(|\)/g) !== -1 && str.search(/\(\d{3}\)/g) === -1){    
           return false;
     
          } else {
          //if all conditions are fulfilled, return true
          return true; 
          }
       }

     //test the code
     telephoneCheck("1 555)555-5555");

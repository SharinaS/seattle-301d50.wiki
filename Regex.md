## Make Regex
https://regex101.com
* This site pulls out certain letters and numbers from strings. 

## Sample Code:
* https://codefellows.github.io/code-301-guide/curriculum/class-04/challenges/DEMO.html
* https://github.com/SharinaS/data-structures-and-algorithms/tree/master/code-challenges/regex

## Examples:
* To get all the l's, simply type in: l
* If you Add g, it will find all the l's 
* If you need to find all the words 'and',type in the word. 
* find a word: [a-z]
* a word that starts with something: find the spaces, then the letter l, then letters: \sl|w+
*i means you can have upper case or lower case, whichever one is easier

See quick reference to right of website, or any cheatsheet online. 

## Three Methods: 
### .test 
* returns true or false
* REGEX.test(str)

let regEx = /\sl\w+/gi
regEx.test(str);
// returns true

let regEx = /\sl\w+/gi


### .match
* str.match(REGEX)
* returns an array that matches your regex.

let regEx = /\sl\w+/gi

str.match(regEx)

// ['lena, 'like']


### .replace
* str.replace(REGEX, thing to replace it with)
* Very useful one

let myRegEx = /\s/gi

string.replace(myRegEx, 'MEOW')

## Example
let myArr = str.split('');

## More
[bB]an(ana)? <--- question mark means, just in case there is an ana at the end of the word, but it might not be. 

# Regex Part 2
* Security, such as a bank pin, can uses regex
    /\d{4}-\d{3}/  <--- requires 4 digits, followed by 3 digits

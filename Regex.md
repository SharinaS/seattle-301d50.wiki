# Make Regex
https://regex101.com
* This site pulls out certain letters and numbers from strings. 

# Sample Code:
* https://codefellows.github.io/code-301-guide/curriculum/class-04/challenges/DEMO.html
* https://github.com/SharinaS/data-structures-and-algorithms/tree/master/code-challenges/regex

# Notes
* To get all the l's, simply type in: l
* If you Add g, it will find all the l's 
* If you need to find all the words 'and',type in the word. 
* find a word: [a-z]
* a word that starts with something: find the spaces, then the letter l, then letters: \sl|w+
*i means you can have upper case or lower case, whichever one is easier

See quick reference to right of website, or any cheatsheet online. 

# Three Methods for Regex: 
### .test 
* returns true or false
* REGEX.test(str)

let regEx = /\sl\w+/gi
regEx.test(str);
// returns true

let regEx = /\sl\w+/gi


## .match
* str.match(REGEX)
* returns an array that matches your regex.

let regEx = /\sl\w+/gi

str.match(regEx)

// ['lena, 'like']


## .replace
* str.replace(REGEX, thing to replace it with)
* Very useful one

let myRegEx = /\s/gi

string.replace(myRegEx, 'MEOW')

# Cheat Sheet
* \w - any word character
* \s - any space
* \S - any non-white space
* \d - any digit 0-9
* \D - any non-digit
* a* - 0 or more of a 
* a+ - one or more of a
* a? - might have an a
* a{3} - exactly 3 a's
* a{3,} - three or more a's
* a{3,6} - between 3 and 6 a's
* [a-r] - any character that is a to r

# Examples
let myArr = str.split('');

## More
[bB]an(ana)? <--- question mark means, just in case there is an ana at the end of the word, but it might not be. 

# Regex Part 2
* Security, such as a bank pin, can uses regex. For example, xxxx-xxx
    
    /\d{4}-\d{3}/gm  <--- requires 4 digits, followed by 3 digits

* match either 2-3 numbers in the second part of the pretend bank pin: xxxx-xx or xxxx-xx

    /\d{4}-\d{2,3}/gm 

## Examples
    //CHALLENGE: RETURN TRUE IF A USER ENTERS THE BIRTHDAY IN THE CORRECT FORMAT. (XX/XX/XXXX)
    const birth = '12/12/1989'
    const regex = /\d{2}\/\d{2}\/\d{4}/gi
    regex.test(birth);

    // CHALLENGE: USING THE SAME INPUT ALSO RETURN TRUE, IF THEY ENTER (XX/XX/XX)

    // CHALLENGE: RETURN AN ARRAY OF THE WORDS THAT CONTAIN THE WORD 'IT' FROM THE BELOW string
    const str = 'I hit a big bug when I sit on it but it was not hit it was bit';
    const regex = /\w*it\w*/gi
    console.log(str.match(regex))

    // CHALLENGE: REMOVE THE FIRST LETTER FROM EACH WORD IN THE FOLLOWING EXCEPT FOR THE FRIST WORD

    const newStr = 'I am a string and I have a lot to say but mostly I just fill up space.'
    const regex = /\s\w/gi
    newStr.replace(regex, ' ');

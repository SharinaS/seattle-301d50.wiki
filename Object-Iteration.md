Reference Code:
https://codefellows.github.io/code-301-guide/curriculum/class-06/challenges/DEMO.html

If there's an object.... 



## let... in
### To iterate through keys in an object. Will output the indexes in an array. If done over an object, you get the keys.
 
`for (let property in luke) {`

`console.log(property);`

`}`

## object.keys
### better way to iterate through keys - creates an array from the keys!

`Object.keys(luke);` <---- luke is the name of the object

## object.value
### iterates through the values of an object, and creates an array from those values

`Object.values(luke);`

## object.entries
### Creates an array of arrays where each key value pair is an array

`Object.entries(luke);` <---- can do an object.entries within object.entries to make a nested for loop

`for (let [key, value] of Object.entries(object1)) {`

  `console.log(`${key}: ${value}`);`

`}`
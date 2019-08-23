## arr.reduce()
* It will iterate over array
* It has answer-so-far, aka the accumulator, value (current value), index, initial value (starting value of the answer-so-far). 
* Returns the last value of the accumulator. 
* It can add everything together, or even reshape the data by turning arrays into objects. 
* We are changing the data, not chopping it. 
* Make sure to use bracket notation to help create the key value pair when working with JS objects.

CHALLENGE: FIND THE SHORTEST STRING = <br>

`const strings = ['abc', 'bc', 'eigi', 'h', 'eklsie'];`

`let shortest = strings.reduce((answerSoFar, string, idx) => {`
  `if value.length < answersoFar.length{`
    `answerSoFar = value;`
  `} `
  `return answerSoFar;`
`}, );`
`console.log(shortest);`

## arr.filter()
* Iterates over an array
* literally filters things out
* resource: https://codefellows.github.io/code-301-guide/curriculum/class-08/challenges/


let arr = [ 1,2,3,4,5,6,7];

let newArr = arr.filter(value => { return value % 2 === 0 }); // we get just even numbers as an array!

***

let arr = ['Julie', 'Jack', 'Lena', 'Peter']

const letterJ = students.filter(value => { if(value.split[0] === 'J') { return true } });

***

let myStudents = [ JS object with key value pairs with name:  and gender: ]

let maleStudent = myStudents.filter(person => { return person.gender === 'male' })
***
let charactersFive = myStudents.filter(person => { return person.name.length === 5; })

let charactersFive = myStudents.filter(person => { if(person.name.length === 5) { return true; })

let charactersFive = myStudents.filter ( person => person.name.length === 5 )


## arr.concat()
* a built in array as a prototype as arrays
* allows you to combine arrays together. 
* You can pass in as many as you like to smush arrays

## arr.indexOf()
* searches the array for a specified item, then returns that item's position.
* can start at a specified position, otherwise it will start at the beginning of the array
* will search until the end of the array.
* -1 is returned if item is not found.
* if the item occurs more than once, the position of only the first item is returned.
* To search from array end, to array start, use lastIndexOf(). 

## arr.join()
* opposite from split
* inserts the argument in between the values

## arr.pop()
* takes the last element off the array and returns it

## arr.push()
* an array method that returns the new length.

## arr.reverse()
* reverses the array

## arr.shift()
* takes the first element and returns that element.
* the length of the array is changed.
* this lets us move the element outside the array, so we can use that element. It doesn't delete it. 

## arr.slice()
* Returns a shallow copy of a portion of an array 
* Original array is not modified
* Can select from begin to end, regarding indexes; end is not included

## arr.splice()
* removes and allows insertion
* If you know the value you want to remove from an array you can use the splice method.
* it changes the contents of an array.
* meant to insert and take out --> splice is like DNA - it takes the DNA from the dino and pulls it out and splices it into unicorns
* signature: array.splice(start[, deleteCount[, item1[, item2[, ...]]]])

## arr.split()
* splits a string into an array of smaller strings
* Add into the () whatever you want it to split by
* ('') split will return all the letters
* if you want it to target one word in a string, it will leave behind a comma where the word was.


## arr.unshift()
* adds the targeted element to the front of the array
* returns the length of the array.
* [].unshift(1) returns 1

## arr.map()
* It does nothing to the original array, and creates a brand new array
* Takes in two parameters, with index being optional - value and index
* store it in a variable as a way to create the array.
* const square = nums.map(number => { return number * number; })
* const addOne = nums.map(value => { return value + 1; })


Another way of writing a for loop which produces index:
for(let index in nums){
nums[index]= nums[index] * nums[index]
}

Another way of writing a for loop which doesn't change the array, which produces the value:
for(let value of nums){
value = value* value;
console.log('!!!', value)
}

Another way of wriing a for loop - it acts on each thing in the array, and doesn't act on the original array
nums.forEeach(number => {
console.log(number * number);
})

## Sample Code:
* https://codefellows.github.io/code-301-guide/curriculum/class-05/challenges/DEMO.html

## Resources
* Code Fellows 301 lecture with Nicholas Carginan
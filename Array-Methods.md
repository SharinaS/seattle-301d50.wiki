arr.concat()
* a built in array as a prototype as arrays
* allows you to combine arrays together. 
* You can pass in as many as you like to smush arrays

arr.indexOf()
* searches the array for a specified item, then returns that item's position.
* can start at a specified position, otherwise it will start at the beginning of the array
* will search until the end of the array.
* -1 is returned if item is not found.
* if the item occurs more than once, the position of only the first item is returned.
* To search from array end, to array start, use lastIndexOf(). 

arr.join()
* opposite from split
* inserts the argument in between the values

arr.pop()
* takes the last element off the array and returns it

arr.push()
* an array method that returns the new length.

arr.reverse()
* reverses the array

arr.shift()
* takes the first element and returns that element.
* the length of the array is changed.
* this lets us move the element outside the array, so we can use that element. It doesn't delete it. 

arr.slice()
* Returns a shallow copy of a portion of an array 
* Original array is not modified
* Can select from begin to end, regarding indexes; end is not included

arr.splice()
* removes and allows insertion
* If you know the value you want to remove from an array you can use the splice method.
* it changes the contents of an array.
* meant to insert and take out --> splice is like DNA - it takes the DNA from the dino and pulls it out and splices it into unicorns
* signature: array.splice(start[, deleteCount[, item1[, item2[, ...]]]])

arr.split()
* splits a string into an array of smaller strings
* Add into the () whatever you want it to split by
* ('') split will return all the letters
* if you want it to target one word in a string, it will leave behind a comma where the word was.


arr.unshift()
* adds the targeted element to the front of the array
* returns the length of the array.
* [].unshift(1) returns 1

## Sample Code:
* https://codefellows.github.io/code-301-guide/curriculum/class-05/challenges/DEMO.html

## Resources
* Code Fellows 301 lecture with Nicholas Carginan
A shortcut to the if statement
## Syntax
condition ? exprIfTrue : exprIfFalse 

## Simple Example from MDN
`var age = 26;`

`var beverage = (age >= 21) ? "Beer" : "Juice";`

`console.log(beverage); // "Beer"`

## Chaining example 
* For stuff that would go in an if/else statement
* From MDN

`function example(…) {`

    `return condition1 ? value1`

         `: condition2 ? value2`

         `: condition3 ? value3`

         `: value4;`

`}`

// Equivalent to:


`function example(…) {`

    `if (condition1) { return value1; }`

    `else if (condition2) { return value2; }`

    `else if (condition3) { return value3; }`

    `else { return value4; }`

`}`

## Resources
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator
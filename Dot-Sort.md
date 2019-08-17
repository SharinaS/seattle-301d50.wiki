## Under the Hood:
dot sort is a built in method, so it uses the most efficient way possible to sort. It sorts numbers based on the first digit of the number, so this doesn't return arrays of numbers in order of actual value. 

## Numbers
`let arr = [89, 23, 1423, -42, 42]`

`arr.sort((a, b) => a - b);`

`// [-42, 23, 42, 89,1423] `

## Words
`arr.sort((a, b) => {`

  `if(a < b {`

    `return -1;`

  `} else if (b < a){`

    `return 1;`

  `} else {`

    `return 0;`

  `}`

`});`

## Ternary for words
`arr.sort((a, b) => {`

  `a > b ? -1 : 1;`

`});`

## Sample Code:
https://github.com/SharinaS/data-structures-and-algorithms/blob/master/code-challenges/sort/challenges-03.test.js

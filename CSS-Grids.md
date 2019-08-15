CSS grids are different from flexbox because you can position items in TWO DIMENSIONS! Columns and rows are now available for styling amazingness. 
For columns, use grid-column-__:__
For rows, use grid-row__:__

starting grid may look like:
#garden {
  display: grid;
  grid-template-columns: 20% 20% 20% 20% 20%;
  grid-template-rows: 20% 20% 20% 20% 20%;
}

grid-column-start: __ ;<---- number of vertical grid lines from the left.

grid-column-end: ___; <----- the grid item can span across multiple columns. 

You can use span keyword (positive values only) to define a grid item based on the desired column width. 
grid-column-end: span 2;

Shorthand for grid-column-start and grid-column-end has a slash that shows the value for the start / end. Like this:
grid-column: 2/4
This is the same as grid-column-start: 2 AND grid-column-end: 4

Shorthand for making a grid over a row, is the same idea as the shorthand for making a grid over a column: 
grid-row:__/__; <--- the first value is the number of rows down, and the number of rows to span.


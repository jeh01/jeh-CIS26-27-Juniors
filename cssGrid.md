Grid Layout - CSS layout mode that divides a webpage into a rectangular grid in which to position pages elements. Unlike Flexbox, which is a one-dimensional layout model, Grid is a two-dimensional layout model.

Grid Container - Any element that has the css property display set to grid to create a block-level grid container box or 
Ex: <div style-"display: grid;"></div>

Grid Item - A child element of a grid container that is by default placed into a single grid cell.

grid-template-columns - property that defines the grid containers number of columns and optionally their widths.
EX: grid-template-columns: 50px 90px auto auto;
= 4 columns, first column is 50px, second column is 90px, third and fourth columns are auto.

gap - this property defines the gap between each grid row and column
ex: gap: 5px 25px;

grid-template-rows: this property finds the height of each row
ex: grid-template-rows: 20px 40px;

justify-content: this property horizontally aligns grid items inside the grid container using values: start, end, center, stretch, space-around, space-between, space-evenly

align-content: this property vertically aligns the grid items inside the grid container using values : start, end, center, stretch, space-around/evenly/between

grid-row: this property lists the grid items starting and ending row line numbers
ex: grid-row: 1/3;

Grid-column: same

grid-area: this property lsits the grid items starting and ending row and column numbers:
ex: row-area: 2/3/4

grid-area - this concept names sections of the grid and allows you to assign elements to certain sections

grid-template-areas: this property specifies the grid lauyout using the named grid items
Flexible Box (Flexbox) - A CSS layout mode that provides an efficient way to lay out elements in a container so the elements behave predictably when the container is resized or viewed on a different screen size

Flex container - An element that has a css property of Display set to Flex

Flex item - Child element of a flex container that is positioned and sized according to varous css flexbox properties

flex-direction - property defines the direction of flex items within the container using values: row, row-reverse, column, column-reverse

gap - property that adds a gap between elements

justify-content - property justifies the flex items within the container using values: flex-start flex-end, center, space-between, space-around, space-evenly

flex-wrap - property determines if/how flex items wrap onto multiple rows and when the container is not wide enough to hold all items, using values: nowrap, wrap, wrap-reverse

flex-basis - property sets the initial length of a flex item, the values can be auto, a percentage, or a length

flex-grow - property sets a proportion that determines how much of the available container space should be assigned to the item. The default is zero, meaning the size should be based on the items.

flex-shrink - property sets a proportion that determines the item's minimum size. The default is 1 meaning the size should shrink at the same rate as other items when the container width shrinks

The shorthand property flex specifies flex-grow, flex-shrink, and flex-basis together.
Ex. flex: 0 1 auto;
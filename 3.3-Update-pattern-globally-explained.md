# Enter()

.enter identifies any DOM elements that need to be added when the joined array is longer than the selection. It’s defined on an update selection (the selection returned by .data):

# Exit()
.exit returns an exit selection which consists of the elements that need to be removed from the DOM, and check which elements need to remain. It keeps the elements that need to remain, and discards the other DOM-elements.

# Remove()
The exit function is usually followed by the remove function. The remove function removes the DOM elements that need to be removed based on the exit selection.

# The general update pattern

This basically is a function
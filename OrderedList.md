ver: 0.3.0

Manages a list of strings or numbers and keeps it prepared for quick access and queries.

###constructor([items])

Sets up the list with initial items.

- `items` (string[],number[]): Array of strings or numbers.

###`.items`

ver: 0.3.0

Sorted array buffer holding list items. Exposed for *read-only* or protected operations only.

###`.addItem(value)`

ver: 0.3.0, returns: number

Adds a single value to the list and returns the position where the value was inserted.

- `value` (string,number): Value to be inserted.

###`.addItems(values)`

ver: 0.3.0, chainable

Adds multiple values to the list and returns a reference to the OrderedList instance.

- `values` (string[],number[]): Array of values to be added.

###`.removeItem(value)`

ver: 0.3.0, returns: number

Removes the first available item matching the value and returns the affected position. Returns -1 when the value is not present in the list.

- `value` (string,number): Value to be removed from the list.

###`.removeItems(values)`

ver: 0.3.0, chainable

Removes all items specified in `values` and returns a reference to the OrderedList instance.

- `values` (string[],number[]): Array of values to be removed.

###`.clear()`

ver: 0.3.0, chainable

Empties the list, returns reference to instance.

###`.spliceIndexOf(value)`

ver: 0.3.0, returns number

Determines the array position where the specified value would be spliced into or out of the list.

- `value` (string,number): Value being searched in the list.

###`.getRange(startValue, endValue)`

ver: 0.3.0, returns array

Returns list items in a sorted array starting from `startValue` up to but not including `endValue`.

- `startValue` (string,number)
- `endValue` (string,number)
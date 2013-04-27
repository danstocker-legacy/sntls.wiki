ver: 0.3.0

Manages a list of strings or numbers and keeps it prepared for quick access and queries.

See [[Hash]] for properties implemented in parent class.

###`.create([items])`

Sets up the list with initial items.

- `items` (string[],number[]): Array of strings or numbers.

###`.addItem(value)`

ver: 0.3.0, returns: number

Adds a single value to the list and returns the position where the value was inserted.

- `value` (string,number): Value to be inserted.

####Example

```javascript
var ol = sntls.OrderedList.create(['b', 'c']);
var pos = ol.addItem('a');
pos // 0
ol.items // ['a', 'b', 'c']
```

###`.addItems(values)`

ver: 0.3.0, chainable

Adds multiple values to the list and returns a reference to the OrderedList instance.

- `values` (string[],number[]): Array of values to be added.

###`.removeItem(value)`

ver: 0.3.0, returns: number

Removes the first available item matching the value and returns the affected position. Returns -1 when the value is not present in the list.

- `value` (string,number): Value to be removed from the list.

####Example

```javascript
var ol = sntls.OrderedList.create(['b', 'c', 'a']);
var pos = ol.removeItem('b');
pos // 1
ol.items // ['a', 'c']
```

###`.removeItems(values)`

ver: 0.3.0, chainable

Removes all items specified in `values` and returns a reference to the OrderedList instance.

- `values` (string[],number[]): Array of values to be removed.

###`.removeRange(startValue, endValue)`

ver: 0.4.0, returns starting position of removed items

Removes a range from the list starting from startValue up to but not including endValue. Neither `startValue` nor `endValue` has to be present in the list.

- `startValue` (string,number)
- `endValue` (string,number)

###`.clear()`

ver: 0.3.0, chainable

Empties the list, returns reference to instance.

###`.spliceIndexOf(value)`

ver: 0.3.0, returns number

Determines the lowest array position where the specified value would be spliced into or out of the list.

- `value` (string,number): Value being searched in the list.

####Example

```javascript
var ol = sntls.OrderedList.create(['foo', 'bar', 'bee']);
ol.spliceIndexOf('bee') // 1
ol.spliceIndexOf('ban') // 0
ol.spliceIndexOf('fun') // 3
```

###`.getRange(startValue, endValue)`

ver: 0.3.0, returns array

Returns list items in a sorted array starting from `startValue` up to but not including `endValue`.

- `startValue` (string,number)
- `endValue` (string,number)

####Example

```javascript
var ol = sntls.OrderedList.create(['foo', 'bar', 'ban', 'bee']);
ol.getRange('bar', 'foo') // ['bar', 'bee', 'foo']
ol.getRange('a', 'bee') // ['ban', 'bar', 'bee']
ol.getRange('foo', 'fun') // ['foo']
```

###`.getRangeAsHash(startValue, endValue)`

ver: 0.4.0, returns `sntls.Hash`

Same as `.getRange()` except result array is wrapped in a `sntls.Hash` object.

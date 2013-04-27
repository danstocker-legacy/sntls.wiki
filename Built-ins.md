Sntls adds methods to built-in objects like `Array`, and `String` for and only for performing ad-hoc type conversions.

`Array`
-------

- `Array.prototype.toPath()`: Creates a `sntls.Path` instance based on the array. The array will be the internal `.asArray` buffer of the new path object.
- `Array.prototype.toOrderedList()`: Creates a `sntls.OrderedList` instance based on the array. The array will be the internal `.items` buffer of the list.
- `Array.prototype.toOrderedStringList()`: Creates a `sntls.OrderedStringList` instance based on the array. The array will be the internal `.items` buffer of the list.

`String`
-------

- `String.prototype.toPath()`: Creates a `sntls.Path` instance based on the string. The string has to represent a valid path.

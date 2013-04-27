Sntls extends built-in objects like `Array`, and `String` for and only for performing ad-hoc type conversions to and only to certain Sntls (or derived) classes.

`Array`
-------

- `Array.prototype.toPath()`: Creates a `sntls.Path` instance based on the array. The array will be the internal `.asArray` buffer of the new path object.

`String`
-------

- `String.prototype.toPath()`: Creates a `sntls.Path` instance based on the string. The string has to represent a valid path.

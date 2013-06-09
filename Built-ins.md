Sntls extends built-in objects like `Array`, and `String` for and only for performing ad-hoc type conversions to and only to certain Sntls (or derived) classes.

`Array`
-------

- `Array.prototype.toPath()`: Creates an `sntls.Path` instance based on the array. The array will be the internal `.asArray` buffer of the new path object.
- `Array.prototype.toQuery()`: Creates an `sntls.Query` instance based on the array. The array will be the internal `.asArray` buffer of the new query object.
- `Array.prototype.toPathOrQuery()`: Creates either an `sntls.Path` or `sntls.Query` instance based on the array, depending on its contents. When the array has items that are `Object`, then a new query instance is returned, or path in any other case. The array will be the internal `.asArray` buffer of the new path or query object.

`String`
-------

- `String.prototype.toPath()`: Creates an `sntls.Path` instance based on the string.
- `String.prototype.toQuery()`: Creates an `sntls.Query` instance based on the string.
- `String.prototype.toPathOrQuery()`: Creates either an `sntls.Path` or `sntls.Query` instance based on the string, depending on its contents. When the string has keys that are any of the valid query expressions ('|', '\', '<'), then a new query instance is returned, or path in any other case.

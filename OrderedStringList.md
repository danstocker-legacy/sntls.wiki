Ordered list extended with functionality specific to strings: fast prefix-based search. Constructor and other methods are identical to those of [`sntls.OrderedList`](OrderedList).

See [[OrderedList]] and [[Hash]] for properties and methods implemented in parent classes.

###`.getRangeByPrefix(prefix, [excludeOriginal])`

ver: 0.3.0, (`excludeOriginal`: 0.4.0) returns array

Retrieves items from the list matching the specified prefix.

- `prefix` (string)
- `excludeOriginal` (boolean): Whether to exclude original prefix value from results. Defaults to `false`.

####Example

```javascript
var osl = sntls.OrderedStringList(['hi', 'hello', 'hire', 'foo']);
osl.getRangeByPrefix('hi') // ['hi', 'hire']
osl.getRangeByPrefix('h') // ['hello', 'hi', 'hire']
```

###`.getRangeByPrefixAsHash(prefix, [excludeOriginal])`

ver: 0.4.0, returns `sntls.Hash`

Same as `.getRangeByPrefix()` except result array is wrapped in a `sntls.Hash` object.

###`.removeAll(value)`

ver: 0.4.0, chainable

Removes all occurrences of a specific string from the list.

- `value` (string)

####Example

```javascript
var osl = sntls.OrderedStringList(['hi', 'hello', 'hire', 'hi', 'foo']);
osl.removeAll('hi') // ['hello', 'hire', 'foo']
```

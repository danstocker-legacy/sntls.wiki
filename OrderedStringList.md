Ordered list extended with functionality specific to strings: fast prefix-based search. Constructor and other methods are identical to those of [`sntls.OrderedList`](OrderedList).

###`.getRangeByPrefix(prefix)`

ver: 0.3.0, returns array

Retrieves items from the list matching the specified prefix.

- `prefix` (string)

####Example

```javascript
var osl = sntls.OrderedStringList(['hi', 'hello', 'hire', 'foo']);
osl.getRangeByPrefix('hi') // ['hi', 'hire']
osl.getRangeByPrefix('h') // ['hello', 'hi', 'hire']
```
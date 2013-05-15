Dictionary for string values specifically. Methods implemented here expect values to be either strings, or other primitives that can be converted to string implicitly (numbers, booleans, etc.).

See [[Dictionary]] for properties implemented in parent class.

###`.create([items])`

ver: 0.6.0

Constructs a dictionary, initialized with the items passed in the optional argument.

- `items` (object): Initial dictionary item buffer.

###`.combineWith(dictionary)`

ver: 0.6.0, returns instance based on class of argument `dictionary`

Combines current dictionary with another dictionary and returns the combined dictionary in a new instance. The result will contain items from the remote dictionary the keys of which are present in the current dictionary as values.

- `dictionary` (sntls.Dictionary)

####Example

```javascript
var left = sntls.StringDictionary.create({foo: 'bar', hello: ['world', 'all']}),
    right = sntls.StringDictionary.create({bar: 'BAR', all: 'ALL'});
left.combineWith(right).items // {foo: "BAR", hello: "ALL"}
```

###`.combineWithSelf(dictionary)`

ver: 0.6.0, returns `sntls.StringDictionary`

Combines current dictionary itself.

See `.combineWith()`

###`.reverse(bufferType)`

ver: 0.6.0, returns `sntls.Dictionary`

Flips keys and values in the dictionary and returns the results in a new instance. Handles multiplicity.

- `bufferType` (function): `Array` or `Object`, specifying the buffer type for the reversed dictionary. Specify `Array` here when you're reverting a dictionary with all-numeric values, and want to treat the result as an array.

####Example

```javascript
var d = sntls.StringDictionary.create({
    foo: 'bar',
    hello: ['world', 'all', 'bar']
});
d.reverse().items // {bar: ["foo", "hello"], world: "hello", all: "hello"}

d = sntls.StringDictionary.create({
    foo: 1,
    hello: [2, 0]
});
d.reverse(Array).items // ['hello', 'foo', 'hello']
```

Data class that manages lookups and dictionaries of strings. In a dictionary, one entry may have a list of counterparts. `sntls.Dictionary` handles item multiplicity seamessly.

See [[Hash]] for properties implemented in parent class.

###`.create([items])`

ver: 0.3.0

Constructs a dictionary, initialized with the items passed in the optional argument.

- `items` (object): Initial dictionary item buffer.

###`.addItem(key, value)`

ver: 0.3.0, chainable

Adds single item to dictionary. Multiple values may be assigned to the same key in one call or subsequent calls to `.addItem()`.

- `key` (string): Key identifying dictionary item.
- `value` (string,string[]): Item value(s).

####Example

```javascript
var d = sntls.Dictionary.create({foo: "bar"});
d.addItem('hello', 'world').items // {foo: "bar", hello: "world"}
d.addItem('foo', 'boo').items // {foo: ["bar", "boo"], hello: "world"}
```

###`.addItems(keys, value)`

ver: 0.3.0, chainable

Adds specified values to multiple keys.

- `keys` (string[]): Array of keys identifying dictionary items.
- `value` (string,string[]): Item value(s).

####Example

```javascript
var d = sntls.Dictionary.create();
d.addItems(['hello', 'greetings'], 'world').items // {hello: "world", greetings: "world"}
d.addItem(['foo', 'hello'], 'bar').items // {hello: ["world", "bar"], greetings: "world", foo: "bar"}
```

###`.getItem(key)`

ver: 0.3.0, returns string or array of strings

Retrieves the value or values associated with `key`.

- `key` (string): Key identifying dictionary item.

###`.combineWith(dictionary)`

ver: 0.3.0, returns `sntls.Dictionary`

Combines current dictionary with another dictionary and returns the combined dictionary in a new instance. The result will contain items from the remote dictionary the keys of which are present in the current dictionary as values.

- `dictionary` (sntls.Dictionary)

####Example

```javascript
var left = sntls.Dictionary.create({foo: 'bar', hello: ['world', 'all']}),
    right = sntls.Dictionary.create({bar: 'BAR', all: 'ALL'});
left.combineWith(right).items // {foo: "BAR", hello: "ALL"}
```

###`.combineWithSelf(dictionary)`

ver: 0.5.0, returns `sntls.Dictionary`

Combines current dictionary itself.

See `.combineWith()`

###`.reverse()`

ver: 0.3.0, returns `sntls.Dictionary`

Flips keys and values in the dictionary and returns the results in a new instance. Handles multiplicity.

####Example

```javascript
var d = sntls.Dictionary.create({
    foo: 'bar',
    hello: ['world', 'all', 'bar']
});
d.reverse().items // {bar: ["foo", "hello"], world: "hello", all: "hello"}
```

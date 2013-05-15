Data class that manages lookups. In a dictionary, one item may have a list of values. `sntls.Dictionary` handles item multiplicity seamessly.

See [[Hash]] for properties implemented in parent class.

###`.create([items])`

ver: 0.3.0

Constructs a dictionary, initialized with the items passed in the optional argument.

- `items` (object): Initial dictionary item buffer.

###`.itemCount`

ver: 0.6.0, type: number

Numeric value reflecting the number of *items* in the dictionary. For RO use only!

###`.valueCount`

ver: 0.6.0, type: number

Numeric value reflecting the number of *values* (with multiplicity) in the dictionary. For RO use Only!

###`.addItem(key, value)`

ver: 0.3.0, chainable

Adds single item to dictionary. Multiple values may be assigned to the same key in one call or subsequent calls to `.addItem()`.

- `key` (string): Key identifying dictionary item.
- `value` (*,*[]): Item value(s).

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
- `value` (*,*[]): Item value(s).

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

###`.removeItem(key, value)`

ver: 0.6.0, chainable

Removes specified value from the specified key.

- `key` (string): Dictionary key to remove the value from
- `value` (*,optional): Value (by reference if object) to be removed from the item. When omitted, or `value` is the single value associated the item, the item is removed altogether.

####Example

```javascript
var d = sntls.Dictionary.create({
    foo: 'bar',
    hello: ['world', 'all', 'bar']
});
d.removeItem('hello', 'bar').items // {foo: 'bar', hello: ['world', 'all']}
```

###`.removeItems(keys, value)`

ver: 0.6.0, chainable

Removes specified value from the specified keys.

- `key` (string): Dictionary key to remove the value from
- `value` (*,optional): Value (by reference if object) to be removed from the items. When omitted, or `value` is the single value associated with an item, the item is removed altogether.

###`.clear()`

ver: 0.6.0, chainable

Clears dictionary items and resets counters.

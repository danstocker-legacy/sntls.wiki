Collections offer ways to manage many objects at a time, change their contents, or perform operations on them as if they were one.

See [[Hash]] for properties implemented in parent class.

###`.create([items])`

The collection constructor accepts an optional argument of initial items.

###`.count`

ver: 0.1.0, type: Number

Number of items in the collection. Writable, but not to be changed externally.

###`.of(template)`

ver: 0.8.0 (0.1.1), returns: `sntls.Collection`

Creates a **specified collection** that is modeled on a template object. Specified collections inherit all methods from the template except those that would be in conflict with the collection class on which they're based. Conflicting methods may be invoked indirectly through `.callOnEachItem()`.

Methods 'inherited' from the template call the corresponding function on each collection item and return a generic collection with the results, except when *all* items return themselves, in which case the original collection is returned. In other words, chainable methods of the template remain chainable on the collection.

- `template` (string[],object,troop.Base,function): Any object that contains method names either in an array, or as indexes in an object. From Troop classes only the methods added by the topmost extension will be taken. Functions are treated as constructors, and `.of()` works with their `.prototype` the same way with any other object passed.

####Examples

```javascript
var specified;
specified = sntls.Collection.of(Array);
specified = sntls.Collection.of(troop.Base);
specified = sntls.Collection.of(['foo', 'bar']);
specified = sntls.Collection.of({
    foo: function () {},
    bar: function () {}
});

sntls.Collection.of(String).create({
    foo: "hello",
    bar: "world"
}).split().items; // {foo: ['h', 'e', 'l', 'l', 'o'], bar: ['w', 'o', 'r', 'l', 'd']}
```

###`.getItem(itemName)`

ver: 0.2.0, returns: any

Retrieves an item from the collection.

- `itemName` (string)

###`.setItem(itemName, item)`

ver: 0.2.0, chainable

Sets an item in the collection. Overwrites previous value (if any).

- `itemName` (string)
- `item` (any)

####Example

```javascript
var coll = sntls.Collection.create();
coll.set('foo', "bar");
coll.get('foo'); // "bar"
```

###`.deleteItem(itemName)`

ver: 0.2.0, chainable

Removes an item form the collection. Fails silently if item does not exist.

- `itemName` (string)

###`.clear()`

ver: 0.1.0, chainable

Clears collection by removing all items and re-setting count to zero.

###`.clone()`

ver: 0.2.0, chainable

Clones collection, ie. creates an instance of the same collection class and initializes it with a shallow copy of the current items buffer.

###`.asType(returnType)`

ver: 0.3.0, returns: `sntls.Collection`

- `returnType` (Collection): Collection class. The returned collection will be an instance of this class, initialized with the caller's items. In fact, the returned collection and the caller will share the same `items` property by reference, thus changes made by one will be reflected in the other.

It is strongly recommended that the caller of `.asType()` is discarded and inly the result is used afterwards.

###`.mergeWith(collection)`

ver: 0.3.0, returns: `sntls.Collection`

Merges current collection with another collection. Collections must have common base classes otherwise merging will fail. Returns merged collection in a new instance. Current collection and argument remain unchanged.

- `collection` (Collection)

###`.getKeysByPrefix(prefix)`

ver: 0.7.0, returns: array of strings

Retrieves item keys as an array, filtered by a prefix. The order of keys in the array is not defined.

- `prefix` (string): Key prefix that keys must match in order to  be included in the result.

```javascript
var c = sntls.Collection.create({
    foo: 1,
    bar: 10,
    force: 100
});
c.getKeysByPrefix('fo'); // ['foo', 'force']
```

###`.getKeysByRegExp(regExp)`

ver: 0.7.0, returns: array of string

Retrieves item keys as an array, filtered by a RegExp. The order of keys in the array is not defined.

- `regExp` (RegExp): Regular expression that keys must match in order to  be included in the result.

```javascript
var c = sntls.Collection.create({
    foo: 1,
    bar: 10,
    force: 100
});
c.getKeysByRegExp(/^..r/); // ['bar', 'force']
```

###`.getKeysByPrefixAsHash(prefix)`

ver: 0.7.0, returns: `sntls.Hash`

Returns collection keys wrapped in a hash instance.

See `.getKeysByPrefix()`

###`.getKeysByRegExpAsHash(regExp)`

ver: 0.7.0, returns: `sntls.Hash`

Returns collection keys wrapped in a hash instance.

See `.getKeysByRegExp()`

###`.filterByKeys(itemNames)`

ver: 0.5.0, returns: `sntls.Collection`

Filters the collection by selecting only the items with the specified names and returning the result in a collection of the same type.

- `itemNames` (string[]): List of item names to be included in the result.

###`.filterByPrefix(prefix)`

ver: 0.7.0, returns: `sntls.Collection`

Filters collection by matching keys against the specified prefix.

The returned collection will be an instance of the same class as the current collection, and will contain items fitting the argument.

- `prefix` (string)

###`.filterByRegExp(regExp)`

ver: 0.7.0, returns: `sntls.Collection`

Filters collection by matching keys against the specified regular expression.

The returned collection will be an instance of the same class as the current collection, and will contain items fitting the argument.

- `regExp` (RegExp)

###`.filterBySelector(selector)`

ver: 0.7.0, returns: `sntls.Collection`

Filters collection applying the specified selector function to each item and returning a new collection including those that returned `true`.

The returned collection will be an instance of the same class as the current collection, and will contain items fitting the argument.

- `selector` (function): Selector function. Receives the collection instance as `this`, the current item as first argument, and the name of the current item as second argument.

####Example

```javascript
// filters items with value higher than 50
c.filterByExpr(function (item, itemName) {
    return item > 50;
}).items; // {force: 100}
```

###`.getSortedValues(comparator)`

ver: 0.5.0 (0.1.0), returns: array

Retrieves collection items in an array, without name information, odered by item names, or, when a comparator function is specified, in the order defined by that (see `Array.sort()`).

- `comparator` (function): Comparator function for sorting items by item names.

###`.getSortedValuesAsHash(comparator)`

ver: 0.5.0, returns: `sntls.Hash`

Returns collection values sorted and wrapped in a hash instance.

See `.getSortedValues()`

###`.forEachItem(handler)`

ver: 0.5.0 (0.3.0), chainable

Iterates over collection items and calls the provided handler function on each. Iteration order is undefined.

- `handler` (function): Callback to be called on each item. The callback handler receives the current item as first argument, item name as second argument, and all other arguments passed to `.forEach()` as the rest of its arguments. The collection instance is passed as `this`.

Iteration commences according to the **initial state** of the collection, with regards to item names and item count. Therefore, any handler function changing the collection will not thwart the iteration process.

####Example

```javascript
c.forEachItem(function (item, itemName, extraParam) {
    alert(itemName + item + extraParam);
}, 'foo'); // outputs: 'foo1foo', 'bar10foo', 'force100foo'
```

###`.forEachItemSorted(handler, [comparator])`

ver: 0.5.0 (0.1.1) (`comparator`: 0.4.0), chainable

Iterates over collection items and calls the provided handler function on each in the order of item names. Other than that, the method behaves the same way as `.forEach()`.

- `comparator` (function): Optional callback for comparing keys when sorting. The context will be set to the collection so item values may be compared too via `this.items`.

###`.mapContents(handler, [returnType])`

ver: 0.5.0 (0.3.0), returns: `sntls.Collection`

Maps a collection to a new collection of type `returnType`, using the specified handler to create each item in the new collection.

- `handler` (function): Takes the arguments `item` and `itemName`, and is expected to return the mapped item for the new collection. Original collection is passed as `this`.
- `returnType` (Collection): Optional class object derived from `sntls.Collection`. The resulting colleciton will be of this class.

####Example

```javascript
c.mapContents(function (item) {
    return 'hello' + item;
}, sntls.Collection.of(String));
```

This will return a specified (string) collection with the items: `{foo: "hello1", bar: "hello10", force: "hello100"}`.

###`.callOnEachItem(methodName)`

ver: 0.8.0 (0.1.0), returns: `sntls.Collection`

Calls a specified method on each item (assuming they're objects and have a method by the given name), and gathers their results in a collection, which is then returned. When the method in question was chainable on *all* items, the collection is returned, similarly to `.of()`.

- `methodName` (string): Name of method to be called one each item.

The rest of the arguments are forwarded to the method calls.

####Example

```javascript
var c = sntls.Collection.create({
    foo: "bar",
    hello: "world"
});
c.callOnEachItem('split').items; // {foo: ['b', 'a', 'r'], hello: ['h', 'e', 'l', 'l', 'o']}
```

Reference
=========

`Collection`
------------

Collections offer ways to manage many objects at a time, change their contents, or perform operations on them as if they were one.

###constructor([items])

The collection constructor accepts an optional argument of initial items.

###`.items`

ver: 0.1.0, type: Object

Object buffer that stores collection items. Writable and public, but for *read-only* operations only. Changing its contents directly may lead to inconsistent collection state.

###`.count`

ver: 0.1.0, type: Number

Number of items in the collection. Writable, but not to be changed externally.

###`.of(template)`

ver: 0.1.1, returns: collection

Creates a **specified collection** that is based on a template object. Specified collections inherit all methods from the template except for `.init` if there is any. Calling such methods call the same function on each collection item and return a generic collection with the results.

- `template` (string[],object,troop.Base,function): Any object that contains method names either in an array, or as indexes in an object. From Troop classes only the methods added by the topmost extension are considered. Functions are treated as constructors, and `.of()` works with their `.prototype` the same way with any other object passed.

####Examples

```javascript
var specified;
specified = Collection.of(Array);
specified = Collection.of(Troop.Base);
specified = Collection.of(['foo', 'bar']);
specified = Collection.of({
    foo: function () {},
    bar: function () {}
});

Collection.of(String).create({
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

###`.merge(collection)`

ver: 0.2.0, returns: collection

Merges current collection with another collection. Collections must have common base classes otherwise merging will fail. Returns merged collection in a new instance. Current collection and argument remain unchanged.

- `collection` (Collection)

###`.keys([re])`

ver: 0.1.0, returns: array of string

Retrieves item keys as an array, optionally filtered by a RegExp or string prefix. The order of keys in the array is not defined.

- `re` (RegExp,string): Filter expression. Only those item names will be returned that fit the regexp or prefix.

```javascript
var c = Collection.create({
    foo: 1,
    bar: 10,
    force: 100
});
c.keys(); // ['foo', 'bar', 'force']
c.keys('fo'); // ['foo', 'force']
```

###`.filter(selector)`

ver: 0.1.0, returns: collection

Filters collection according to a selector expression. The returned collection will be an instance of the same class as the current collection, and will contain items fitting the selector.

- `selector` (function,string,RegExp): Expression that specifies which items to keep in the filtered result. When string or RegExp, the same rules apply as with `.keys()`. When function, `selector` receives the item as `this` and the item name as first argument, and is expected to return true or false depending on whether the current item is to be included in the filtered result.

####Example

```javascript
// filters items with value higher than 50
c.filter(function (itemName) {
    return this > 50;
}).items; // {force: 100}
```

###`.asArray()`

ver: 0.1.0, returns: array

Retrieves collection items in an array, without item name information. Item order is not defined.

###`.asSortedArray(comparator)`

ver: 0.1.0, returns: array

Retrieves collection items in an array, without name information, odered by item names, or, when a comparator function is specified, in the order defined by that (see `Array.sort()`).

- `comparator` (function): Comparator function for sorting items by item names.

###`.forEach(handler)`

ver: 0.1.0, chainable

Iterates over collection items and calls the provided handler function on each. Iteration order is undefined.

- `handler` (function): Callback to be called on each item. The callback handler receives the current item as `this`, the item name as first argument, and all other arguments passed to `.forEach()` as the rest of its arguments.

Iteration commences according to the **initial state** of the collection, with regards to item names and item count. Therefore, any handler function changing the collection will not thwart the iteration process.

####Example

```javascript
c.forEach(function (itemName, extraParam) {
    alert(itemName + this + extraParam);
}, 'foo'); // outputs: 'foo1foo', 'bar10foo', 'force100foo'
```

###`.forNext(handler)`

ver: 0.1.1, chainable

Iterates over collection items and calls the provided handler function on each in the order of item names. Other than that, the method behaves the same way as `.forEach()`.

###`.callEach(methodName)`

ver: 0.1.0, returns: collection

Calls a specified method on each item (assuming they're objects and have a method by the given name), and gathers their results in a collection, which is then returned.

- `methodName` (string): Name of method to be called one each item.

The rest of the arguments are forwarded to the method calls.

####Example

```javascript
var c = Collection.create({
    foo: "bar",
    hello: "world"
});
c.callEach('split').items; // {foo: ['b', 'a', 'r'], hello: ['h', 'e', 'l', 'l', 'o']}
```

`JournalingCollection`
----------------------

Journaling collections are an extension of the general collection, adding a feature to log all changes suffered by the collection. Most of `JournalingCollection`'s API is identical to that of `Collection`, so only the differences will be discussed.

`JournalingCollection` overrides methods `.setItem()`, `.deleteItem()`, and `.clear()`.

###`.log`

ver: 0.1.2, type: array

Stores the collection log. Log entries are plain objects with three properties:

```javascript
{
    method: 'add', // 'add', 'change', or 'remove' 
    name: 'itemName', // name of affected item
    item: {} // item before the change
}
```

###`.resetLog()`

ver: 0.1.2, chainable

Resets the log, removing all log entries and thus all references to past items. Since the log holds reference to items that may not be present in the current collection, it is important to reset the log once it's no longer necessary.

`Profile`
---------

Profiles register a set of counters that objects may increase or decrease as a way of gathering statistics.

###`.counters`

ver: 0.2.0, type: object

Registers individual named counters that make up the profile.

###`.inc(counterName, [amount])`

ver: 0.2.0, chainable

Increases counter by 1, or optionally, `amount`.

- `counterName` (string): Specifies the counter to be incremented.
- `amount` (Number): Amount with ehich the counter is to be increased. Optional, default: 1.

###`.dec(counterName, [amount])`

ver: 0.2.0, chainable

Decreases counter by 1, or optionally, `amount`.

- `counterName` (string): Specifies the counter to be decremented.
- `amount` (Number): Amount with ehich the counter is to be decreased. Optional, default: 1.

###`.getCount(counterName)`

ver: 0.2.0; returns: Number

Retrieves the current value of the specified counter.

- `counterName` (string)

###`.getCounters()`

ver: 0.2.0, returns: Object

Retrieves the `.counters` property. For durect access, same as `.counters`, which is faster b/c of the lack of a function invocation. However, it is handy when the profile is part of a (specified) collection.

###`.reset()`

ver: 0.2.0, chainable

Resets the profile by emptying the counters buffer.

`ProfileCollection`
-------------------

Shorthand for a (specified) collection of Profile objects. Doesn't add any features of its own.

###Example

```javascript
var pc = sntls.ProfileCollection.create();
pc.setItem('foo', sntls.Profile.create());
pc.inc('hello');
pc.setItem('bar', sntls.Profile.create());
pc.inc('hello');
pc.getCounters().items; // {foo: {hello: 2}, bar: {hello: 1}}
```

`Profiled`
----------

*Trait* allowing objects to be profiled and/or to contribute to profiles of other objects.

###`.initProfiled(profileId, [profiles])`

ver: 0.2.0, chainable

Initializes profile for the current instance. Creates a `.profile` property on the object.

- `profileId` (string): String that identifies the current object in a profile collection. Each profiled instance is issued a profile collection under its `.profile` property, not single profile. This way, any contribution to the profile will be reflected in all profiles and consequently those objects by which they were created.
- `profiles` (ProfileCollection): Optional profile collection. When specified, the current profiled object will add its own profile to this collection. When ommitted, a new profile collection will be created with one profile in it.

###`.getProfile()`

ver: 0.2.0, returns: ProfileCollection

Retrieves the `.profile` property of the profiled object.
Reference
=========

`Collection`
------------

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

###`.clone()`

ver: 0.2.0, chainable

Clones collection, ie. creates an instance of the same collection class and initializes it with a shallow copy of the current items buffer.

###`.merge(collection)`

ver: 0.2.0, returns: collection

Merges current collection with another collection. Collections must have common base classes otherwise merging will fail. Returns merged collection in a new instance. Current collection and argument remain unchanged.

- `collection` (Collection)

`JournalingCollection`
----------------------

`Profile`
---------

`ProfileCollection`
-------------------

`Profiled`
----------
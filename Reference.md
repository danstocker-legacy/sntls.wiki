Reference
=========

`Collection`
------------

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

`JournalingCollection`
----------------------

`Profile`
---------

`ProfileCollection`
-------------------

`Profiled`
----------
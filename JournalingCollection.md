Journaling collections are an extension of the general collection, adding a feature to log all changes suffered by the collection. Most of `JournalingCollection`'s API is identical to that of `Collection`, so only the differences will be discussed.

`JournalingCollection` overrides methods `.setItem()`, `.deleteItem()`, and `.clear()`.

See [[Collection]] and [[Hash]] for properties and methods implemented in parent classes.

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
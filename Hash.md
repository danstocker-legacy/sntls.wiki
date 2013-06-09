Class `sntls.Hash` is a common base for all data-aware classes. Its purpose is to provide an simple, and easily extensible interface for conversions between various data structures that are derived from it.

###`.create([items])`

Creates a new hash instance initialized with `items`.

- `items` (Array,Object): Initial items the hash gets populated with.

###`.items`

ver: 0.4.0, type: object or array

Object buffer that stores hash items. Writable and public, for fast *read* access only. Changing its contents directly may lead to inconsistent state.

###`.getFirstKey()`

ver: 0.8.0, returns: string

Retrieves the first available key it can find. If hash has more than one items, the return value can be any of the hash's keys. Result does not necessarily correspond to the return value of `.getFirstValue()`.

###`.getKeys()`

ver: 0.6.0, returns: array of string

Retrieves item keys as an array. The order of keys in the array is not defined.

###`.getKeysAsHash()`

ver: 0.6.0, returns: `sntls.Hash`

Returns collection keys wrapped in a hash instance.

See `.getKeys()`

###`.getFirstValue()`

ver: 0.8.0, returns: any

Retrieves the first available value it can find. If hash has more than one items, the return value can be any of the hash's values. Result does not necessarily correspond to the return value of `.getFirstKey()`.

###`.getValues()`

ver: 0.6.0, returns: array

Retrieves collection items in an array, without item name information. Item order is not defined.

###`.getValuesAsHash()`

ver: 0.6.0, returns: `sntls.Hash`

Returns collection values wrapped in a hash instance.

See `.getValues()`

###`.clear()`

ver: 0.6.0, chainable

Clears hash by replacing items buffer with an empty one. Observes current buffer type, ie. if hash was array based, the new buffer will be also array.

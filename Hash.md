Class `sntls.Hash` is a common base for all data-aware classes. Its purpose is to provide an simple, and easily extensible interface for conversions between various data structures that are derived from it.

###`.create([items], [readOnly])`

Creates a new hash instance initialized with `items`, and read only flag set to `readOnly`.

- `items` (Array,Object): Initial items the hash gets populated with.
- `readOnly` (boolean): Flag telling derived classes if they should allow modifying the hash.

###`.items`

ver: 0.4.0, type: object or array

Object buffer that stores hash items. Writable and public, for fast *read* access only. Changing its contents directly may lead to inconsistent state.

###`.readOnly`

ver: 0.4.0, type: boolean

Flag telling derived classes if they should allow modifying the hash.

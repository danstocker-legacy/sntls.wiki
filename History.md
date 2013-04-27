0.4.0
-----

This version introduces breaking API changes:

- Path type arguments no longer accepted as string or array, only as `sntls.Path` instance (see entry about built-ins)
- `sntls.Path.equal()` renamed to `.equals()`

Other changes

- Strict mode
- Data classes have a common ancestor: `sntls.Hash`
- Range operations in `sntls.OrderedList`
- `sntls.OrderedStringList.removeAll()` for removing all occurrences of a string
- `sntls.Collection.forNext()` can be supplied a custom comparator
- Built-in extensions for creating ad-hoc `Path` instances from arrays and strings
- Bug fixes and performance improvements
- Additional tests for existing code
- Annotation improvements

0.3.2
-----

- Default state for state layers in `sntls.Stateful`
- `sntls.Stateful.currentState()` added to acquire current state
- Code cleanup and annotation improvements

0.3.1
-----

- Missing classes added to build config (and thus to downloads)
- Readme and package update

0.3.0
-----

This version has some new classes as well as breaking (API) changes.

- Callback argument list changed in collection iteration methods (`.forEach()`, `.forNext()`) to conform with ES standards
- Renamed `sntls.Collection.merge()` to `.mergeWith()`
- Conflict resolution when merging collections
- Collection mapping (`sntls.Collection.map()`)
- Collection type switch (`sntls.Collection.asType()`)
- Class `sntls.Path` for managing object paths
- Classes `sntls.OrderedList` and `sntls.OrderedStringList` for managing and fast querying of arrays 
- Class `sntls.Dictionary` for lookup / dictionary management
- Class `sntls.StateMatrix` and trait `sntls.Stateful` for stateful classes
- Class `sntls.Tree` for building and accessing tree-like object structures (more functionality will be added)
- Safer collection iteration
- Path resolution addes to `utils` namespace
- Heavy annotation improvements (jsDoc)
- Lib prepared for NPM
- Added [node-webkit](https://github.com/rogerwang/node-webkit) compatibility
- Various fixes and improvements

0.2.0
-----

- Specified collections may be based on Troop classes
- Method conflicts handled in specified collections: model class methods win exept for `.init`
- Support for basic object types (Array, Number, String, etc.) in specified collections under ES3
- `Collection.merge()` added
- `Collection.clone()` added
- Collection's `.get`, `.set`, `.unset` renamed to `.getItem`, `.setItem`, `.deleteItem` respectively
- Profiles introduced
- Utils namespace intoduced
- `utils.shallowCopy()` added
- Various fixes

0.1.2
-----

- Journaling collection introduced
- Transitioned to common build process
- Missing Node require for `dessert` added

0.1.1
-----

- Improvements to specified collections
- Filtering collection by string prefix
- `.forNext()` introduced for ordered enumeration
- Unit tests transitioned to jsTestDriver
- Various fixes

0.1.0
-----

- Collection introduced
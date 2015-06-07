0.20.3
------

- Fixes `Tree.unsetKey()` for the arguments of the change handler callback.
- Adds `Tree.appendNode()` for merging objects and arrays into a node.
- Adds change handler to `Tree.clear()` and `Tree.setNode()`.

0.20.2
------

Various improvement & fixes

0.20.1
------

Fixes `Debouncer` for quasi-recursive use.

0.20.0
------

Breaking change: Changes `Debouncer` to return (Q) promise.

0.19.1
------

- Adds `sntls.Debouncer`, taken from [candystore](https://github.com/danstocker/candystore)
- Various improvements & fixes

0.19.0
------

Breaking change: Removes unused classes

- `Lineage`
- `Profile`, `ProfileCollection`
- `Profiled`
- `Progenitor`
- `Stateful`
- `StateMatrix`, `StateMatrixCollection`
- `JournalingCollection`

The removed classes were made available in [nsntls](https://github.com/danstocker/nsntls).

0.18.0
------

Breaking changes:

- `sntls.Path` constructor accepts only array. If you need to convert a string to a path, use `String.toPath()` as before. Example: `"hello>world".toPath()`
- `sntls.Query` constructor accepts only *prepared* query arrays. Prepared arrays contain either strings or `KeyValuePattern` instances. If you need to convert a string, or unprepared array to `Query`, use the conversion methods (`Array.toQuery()` and `String.toQuery`) as before.

0.17.4
------

Fixes `sntls.Tree.unsetPath()` for paths that don't exist in the tree.

0.17.3
------

- Adds reverse order to `OrderedList`
- Adds missing `.clone()` override to `OrderedList`
- Various improvements and fixes

0.17.1 - 0.17.2
---------------

Various fixes and improvements.

0.17.0
------

Breaking changes:

- Skipper key-value pattern now able to skip zero keys in the path. Until now, the expression `'\>foo'.toQuery()` was unable to traverse the path `'foo'.toPath()`. This is a powerful change for building lookup indexes. For instance, one can build an index tree of tags or keywords, and see if any path matches a subset of those keywords. Eg. `'\>bar>\>foo>\'.toQuery()` would fetch all nodes from the tree having both 'bar' and 'foo' on their paths (in this order).

Other changes:

- Adds `KeyValuePattern.matchesValue()`.
- Adds new symbol for matching primitive values: `"`. The query `'foo>bar>"'.toQuery()` will match all leaf nodes right under `foo>bar`.

0.16.5
------

- Fixes query - path matching algorithm.

0.16.4
------

- Fixes callback handling in `Tree.unsetKey()` and `Tree.unsetPath()` when path is root (empty);

0.16.3
------

- Allows unsetting empty paths in `Tree`, being equivalent to calling.clear()
    - `.unsetNode([].toPath())`
    - `.unsetKey([].toPath())`
    - `.unsetPath([].toPath())`
- Adds `Tree.moveNode(fromPath, toPath)` for moving nodes in a single step. Uses `.unsetNode()` and `.setNode()` internally.

0.16.2
------

This version brings an important addition to querying trees. From now on, individual key-value patterns in a `Query` may be marked as return value, allowing for complex queries to be expressed in a more concise form and be executed a lot faster.

For instance, let's assume that the tree `people` contains person nodes that have `name` and `gender` fields. In order to get the names of all girls prior to this update you would have to do something like this:

    people
        // obtaining all paths to matching gender fields
        .queryPathsAsHash('person>|>gender^female'.toQuery())
        // changing gender paths to name paths
        .toCollection()
        .callOnEachItem('trimRight')
        .callOnEachItem('appendKey', 'name')
        // querying name fields
        .passEachItemTo(people.getNode, people)
        .items

Which now would look like:

    people
        // querying person records w/ matching gender
        .queryValuesAsHash('person>{|}>gender^female'.toQuery())
        .toTree()
        // querying names from matching records
        .queryValues('|>name'.toQuery())

Check this [jsFiddle](http://jsfiddle.net/danstocker/5Zzj4/) for more details.

Other changes:

- Adds optional bracket and curly brace marker to `KeyValuePattern`. Markers do not influence pattern matching, and have no meaning on their own.
    - When converting from string, use brackets / curly braces, eg. `'{foo^bar}'.toKVP()`
    - `.setMarker()` sets marker on a KVP.
    - `.getMarker()` obtains marker for a KVP.

0.16.1
------

Updates all `Hash`-based classes to add conversion methods to `sntls.Hash` using `troop` 0.7.2's postponed amendment feature.

0.16.0
------

Breaking changes:

- Renames `QueryPattern` to the more expressive `KeyValuePattern`.
    - Adds `.toKVP()` shorthand to `String` and `Array` as equivalent to `.toKeyValuePattern()`.

Other changes:

- Introduces `Set` for basic set operations.
- Adds `Path.isRootOf()` and `Query.isRootOf()` as an opposite to `.isRelativeTo()`.
- Fixes path deletion bug in `Tree`.
- Fixes filtering collections by keys.
- Fixes property collection in `Collection`.
- Moves item getter and cloning methods to `Hash`, previously only available in `Collection`.
- Adds `Dictionary.clone()`.
- Adds conversion methods to `Array` to all `Hash`-based classes of *sntls*.
- Various fixes and improvements

0.15.0
------

This release introduces a couple of major improvements based on the new, multiple-inheritance-like trait mechanism of Troop 0.7.0.

Breaking changes:

- Renames `Path.trim()` to `Path.trimRight()`
- Renames trait initializers in accordance w/ new trait rules:
    - `sntls.Stateful.initStateful() -> `sntls.Stateful.init()`
    - `sntls.Profiled.initProfiled() -> `sntls.Profiled.init()`

Other changes:

- Introduces new traits:
    - `sntls.Documented` for storing basic metadata (class name, instance ID) on classes & instances.
    - `sntls.Managed` for keeping track of instances of a class and accessing them by their unique IDs.
    - `sntls.Progenitor` for establishing parent-children relations between instances (of the same class or different classes bearing this trait).
- Introduces new class: `sntls.Lineage` for keeping track of instance ancestry.
- Introduces `Path.trimLeft()`
- Introduces to `sntls.Collection`:
    - `.createWithEachItem()`
    - `.filterByType()`
- Removes certain unnecessary assertions
- Various documentation improvements

0.14.2
------

- Callbacks in unset methods in `sntls.Tree` now receive modified value as second argument.
- `sntls.Path` introduces `.getLastKey()`, `.appendKey()`, and `.prependKey()`.
- Various fixes.

0.14.1
------

`sntls.Collection.of()` now delegates all methods from the template's prototype chain if the template is a Troop class.

0.14.0
------

Breaking changes:

- Buffer type option removed from `sntls.StringCollection.reverse()`
- `sntls.Collection.mapKeys()` always returns new collection with object type buffer.

Other changes:

- Introduced `sntls.Hash.changeBufferTypeTo()` for switch hash buffer type between `Array` and `Object`.

0.13.0
------

Breaking changes:

- On-demand counters in Hash-based classes: uninitialized until first iteration.
- Property `.count` renamed to `.keyCount` in `sntls.Collection`

Other changes:

- Counter getter methods introduced in:
    - `sntls.Hash`: `.getKeyCount()`
    - `sntls.Dictionary`: `.getItemCount()`

Both applies to subclasses too.

0.12.2
------

- Fixed 'enumerable' attribute of built-in extensions. Now sntls-specific conversion methods for Array and String are no longer visible in eg. console logs.

0.12.1
------

- Added optional `offset` and `limit` arguments to range-retrieval methods:
    - `sntls.OrderedList.getRange()`
    - `sntls.OrderedList.getRangeAsHash()`
    - `sntls.OrderedStringList.getRangeByPrefix()`
    - `sntls.OrderedStringList.getRangeByPrefixAsHash()`

0.12.0
------

Breaking changes:

- Static class `sntls.utils` renamed to `sntls.Utils` to comply with naming conventions (namespaces lowercase, Classes uppercase).
- `sntls.Collection.mapContents()` renamed to `.mapValues()`.

Other changes:

- Introduced `sntls.Collection.mapKeys()` for mapping collections to a different key set.
- Extended `sntls.Path.trim()` with an optional parameter `count` specifying the number of keys to remove.

0.11.0
------

Breaking changes:

- `context` argument added to methods of `sntls.Collection`
    - `.passEachItemTo()`
    - `.forEachItemSorted()`
    - `.mapContents()`
- Public properties renamed in `sntls.Dictionary`
    - `.itemCount` -> `.keyCount`
    - `.valueCount` -> `.itemCount`
- Public properties renamed in `sntls.JournalingCollection`
    - In journal entries, property `name` was renamed to `key`.

Other changes:

- `context` argument added to other methods in `sntls.Collection`
    - `.forEachItem()`
    - `.filterBySelector()`
- Various fixes and improvements.
- Various annotation and documentation improvements.

0.10.3
------

- Added `Collection.collectProperty()` for quickly gathering item properties.
- Added `Collection.passEachItemTo()` as alternative to mapping.
- Documentation updates

0.10.2
------

Library wiki merged in to annotation for aut-generated documentation.

0.10.1
------

- Added `sntls.QueryPattern` class for describing non-literal key items in a query.
- Optional splice mode for `sntls.Tree.unsetKey` and `sntls.Tree.unsetPath` for removing items from array nodes.
- Value expression added to query (eg. `foo>bar^hello` matches `{foo:{bar:"hello"}}`)
- Traversal-related bugs fixed in `sntls.RecursiveTreeWalker`.
- Various fixes and improvements
- Annotations prepared to jsDoc output.

0.10.0
------

Breaking changes:

- Path resolution functionality removed from `sntls.Path`. It was breaking consistency with classes derived from `Path` (especially `sntls.Query`). Identical functionality has been added to `sntls.Tree`. Affected methods:
    - `.resolve()`
    - `.resolveOrBuild()`

Other changes:

- Traversal added to `sntls.Tree`. Consult wiki for details. New classes:
    - `sntls.TreeWalker`
    - `sntls.IterativeTreeWalker`
    - `sntls.RecursiveTreeWalker`

0.9.1
-----

- Path appending added
- Various dependency upgrades

0.9.0
-----

Functionally identical to 0.8.0, but includes a namespace related breaking change.

Namespace exported directly. (As in `var sntls = require('sntls');` when imported.)

0.8.1
-----

Identical to 0.8.0

Troop upgraded to 0.4.0

0.8.0
-----

This version introduces breaking changes to `sntls.Path` and `sntls.Collection`:

- Path components (keys) are now URI encoded, to ensure 1:1 conversion between string and array representation.
- Path delimiter changed to '>' as consequence of URI encoding.
- Path modification methods changed to modify path buffer
    - `.trim()`
    - `.prepend()`
- Generated methods in specified collections return the collection (`this`) when and only when *all* item methods have returned themselves.
- Method conflict resolution in specified collections fixed by letting base collection methods win. Lost methods delegated by the template can still be invoked though `.callOnEachItem()`.

Other changes:

- Single key & value extraction from `sntls.Hash`-based classes.
    - `.getFirstKey()`: extracts first available key
    - `.getFirstValue()`: extracts first available value
- `sntls.Query` added
- `String.prototype` extended with conversion method to either path or query (depending on content)
    - `.toPathOrQuery()`
- Grunt based testing and build

0.7.2
-----

- Package dependencies updated to work in IE8.
- ES3 specific code removed from `sntls.Collection`

0.7.1
-----

Identical to 0.7.0

Re-published to npm due to broken package.

0.7.0
-----

This version introduces the following breaking change:

- Key extraction and filtering methods in `sntls.Collection` separated by argument type:
    - `.getKeys()` -> `.getKeysByPrefix({string})` and `.getKeysByRegExp({RegExp})`
    - `.getKeysAsHash()` -> `.getKeysByPrefixAsHash({string})` and `.getKeysByRegExpAsHash({string})`
    - `.filterByExpr()` -> `.filterByPrefix({string})`, `.filterByRegExp({RegExp})`, and `.filterBySelector({function})`

Other changes:

- `sntls.Dictionary.getItem()` accepts numeric key argument

0.6.0
-----

This version introduces the following breaking change:

- Methods of `sntls.Dictionary` dealing with string values moved to new class `sntls.StringDictionary`. If you're using these methods, instantiate a `StringDictionary` instead of `Dictionary`. `Dictionary` is now a general dictionary able to manage any value type.
    - `.combineWith()`
    - `.combineWithSelf()`
    - `.reverse()`

Other changes:

- Read only mode (and support for it) eliminated from classes based on `sntls.Hash`. Implementing RO behavior could not be guaranteed in derived classes.
- Data manipulation methods added to `sntls.Dictionary`
    - `.removeItem()`
    - `.removeItems()`
- Counting items and values in `sntls.Dictionary`
- Key-value reversal in `sntls.StringDictionary` may take an argument specifying item buffer type of reversed dictionary.
- Extraction of keys and values, as well as clearing items moved to `sntls.Hash`, making it available to all `Hash`-based classes.
- Type of combined dictionary in `StringDictionary.combineWith()` is determined by right operand.
- Key extraction improved in `sntls.Collection`.
- Built-in extensions in `sntls.Path` are now non-enumerable.
- Various fixes and improvements

0.5.0
-----

This version introduces breaking API changes:

- A lot of the method names in `sntls.Collection` were renamed for compliance with semantic naming conventions, and avoiding possible conflicts with built-in types that may serve as basis for specified collections. (Esp. `Array`)
    - `.keys()` -> `.getKeys()`
    - `.filter()` -> `.filterByExpr()` (avoids `Array` conflict)
    - `.asArray()` -> `.getValues()`
    - `.asSortedArray()` -> `.getSortedValues()`
    - `.forEach()` -> `.forEachItem()` (avoids `Array` conflict)
    - `.forNext()` -> `.forEachItemSorted()`
    - `.map()` -> `.mapContents()` (avoids `Array` conflict)
    - `.callEach()` -> `.callOnEachItem()`
- `OrderedStringCollection.removeAll()` renamed to `.removeEvery()`

Other changes

- `Hash` to `Collection` may be specified a return (collection-based) type
- `Collection.filterByKeys()` filters collection by a list of specified item names (keys)
- Getters for `Collection` item keys, values, and sorted values as `Hash`
    - `.getKeysAsHash()`
    - `.getValuesAsHash()`
    - `.getSortedValuesAsHash()`
- Pre-defined specified collections based on built-in types
    - `sntls.ArrayCollection`
    - `sntls.DateCollection`
    - `sntls.StringCollection`
- Collections buffer type (`Array` or `Object`) is retained by methods that return a collection.
- `Dictionary` retains buffer type (`Array` or `Object`) of left operand on `.combineWith()`.
- `Dictionary.combineWithSelf()` combines dictionary with itself.
- Performance improvements
- Internal re-structuring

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
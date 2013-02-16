History
=======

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
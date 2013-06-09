Query describes a pattern of paths. There are three symbols that match keys:

- '|' (pipe) matches all values on a key. Eg. 'hello>|>world' would match 'hello>dear>world' as well as 'hello>>world'
- '<' separates optional key values. Eg. 'hello>world<all' would match 'hello>world' and 'hello>all' but not 'hello>people'
- '\' skips all keys until next pattern in the query is matched. Eg. 'hello>\>world' would match 'hello>people>of>the>world' as well as 'hello>world', but not 'hello>all'

See [[Path]] for properties implemented in parent class.

###`.create(query)`

Constructs query instance and populates it with query information.

- `query` (string,string[]): Query in either string representation ('>'-separated, eg. "this>is>|>query") or array representation (eg. ['this', 'is', {symbol: '|'}, 'path']). When query is given as string, keys are URI decoded or translated to the corresponding pattern object before adding them to the internal buffer.

###`.getStemPath()`

ver: 0.8.0, returns: `sntls.Path`

Extracts the longest available path (from the root) from a query.

####Example

```javascript
sntls.Query.create('hello>world>|>foo>\>bar').getStemPath(); // path 'hello>world'
```

###`.matchesPath(path)`

ver: 0.8.0, returns: boolean

Determines whether the specified path matches the current query.

- `path` (`sntls.Path`): Path to be tested against the current query.

###`.toString()`

ver: 0.8.0, returns string

Returns the string representation for the query, keys URI encoded and separated by '>', patterns converted back to their symbol form ('|', '\', and '<').

####Example

```javascript
sntls.Query.create(['test', sntls.Query.PATTERN_ASTERISK, 'path']).toString() // "test>|>path"
```
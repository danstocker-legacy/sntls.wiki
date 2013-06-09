Represents a path in a tree-like structure, where each part of the array corresponds to a node name in the tree. The path is essentially an array of strings.

###`.create(path)`

Constructs path instance and populates it with path information.

- `path` (string,string[]): Path in either string representation ('>'-separated, eg. "this>is>a>path") or array representation (eg. ['this', 'is', 'a', 'path']). When path is given as string, keys are URI decoded before adding them to the internal buffer.

###`.asArray`

ver: 0.3.0, type: array of strings

Path in array representation. Not to be modified.

###`.clone()`

ver: 0.3.0, returns `sntls.Path` or derived

Returns a new instance of the same class as the current path, initialized with identical path information.

###`.trim()`

ver: 0.8.0, returns `sntls.Path` or derived

Chips off the last key from the path. **Modifies buffer!**

####Example

```javascript
var p = sntls.Path.create('test>path>it>is');
p.trim().asArray // ['test', 'path', 'it']
```

###`.prepend(path)`

ver: 0.8.0, returns `sntls.Path` or derived

Prepends the current path with the specified path. **Modifies buffer!**

- `path` (sntls.Path): Path to prepend the current path with.

####Example

```javascript
var p = sntls.Path.create('test>path');
p.prepend('foo.bar').asArray // ['foo', 'bar', 'test', 'path']
```

###`.resolve(context)`

version 0.3.0: returns *

Attempts to fetch the data stored on the path relative to the context object. Returns whatever it finds there, or if the specified path does not exist on the context, `undefined`.

- `context` (object): Context object

###Example

```javascript
var p = sntls.Path.create('foo>bar');
p.resolve({
    foo: {bar: 'hello'}
}) // "hello"
p.resolve({}) // undefined
```

###`.resolveOrBuild(context)`

version 0.3.0: returns object

Same as `.resolve()` except when path does not exist on context, it creates it.

###`.equals(path)`

ver: 0.4.0, returns boolean

Checks whether current path and provided path are identical by value.

- `path` (sntls.Path): Operand

####Example

```javascript
var p = sntls.Path.create('foo>bar');
p.equal('foo.bar') // true
p.equal('hello.world') // false
```

###`.isRelativeTo(path)`

ver: 0.4.0, returns boolean

Checks whether the current path is relative to the provided path.

- `path` (sntls.Path): Operand

####Example

```javascript
var p = sntls.Path.create('foo>bar');
p.isRelativeTo('foo') // true
p.isRelativeTo('foo.bar.hello') // false
```

###`.toString()`

ver: 0.8.0, returns string

Returns the string representation for the path, keys URI encoded and separated by '>'.

####Example

```javascript
sntls.Path.create(['test', 'path']).toString() // "test>path"
```
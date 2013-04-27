Shorthand for a (specified) collection of Profile objects. Doesn't add any features of its own.

See [[Collection]] for properties and methods implemented in parent class.

###Example

```javascript
var pc = sntls.ProfileCollection.create();
pc.setItem('foo', sntls.Profile.create());
pc.inc('hello');
pc.setItem('bar', sntls.Profile.create());
pc.inc('hello');
pc.getCounters().items; // {foo: {hello: 2}, bar: {hello: 1}}
```
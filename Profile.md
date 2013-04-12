Profiles register a set of counters that objects may increase or decrease as a way of gathering statistics.

###`.counters`

ver: 0.2.0, type: object

Registers individual named counters that make up the profile.

###`.inc(counterName, [amount])`

ver: 0.2.0, chainable

Increases counter by 1, or optionally, `amount`.

- `counterName` (string): Specifies the counter to be incremented.
- `amount` (Number): Amount with ehich the counter is to be increased. Optional, default: 1.

###`.dec(counterName, [amount])`

ver: 0.2.0, chainable

Decreases counter by 1, or optionally, `amount`.

- `counterName` (string): Specifies the counter to be decremented.
- `amount` (Number): Amount with ehich the counter is to be decreased. Optional, default: 1.

###`.getCount(counterName)`

ver: 0.2.0; returns: Number

Retrieves the current value of the specified counter.

- `counterName` (string)

###`.getCounters()`

ver: 0.2.0, returns: Object

Retrieves the `.counters` property. For durect access, same as `.counters`, which is faster b/c of the lack of a function invocation. However, it is handy when the profile is part of a (specified) collection.

###`.reset()`

ver: 0.2.0, chainable

Resets the profile by emptying the counters buffer.
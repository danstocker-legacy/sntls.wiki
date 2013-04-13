Associates edges between named vertices with data load. Named "StateMatrix" because it is aimed to be used for storing information about transitions between named states of a class or instance.

###constructor()

0.3.0

Initializes trasition edges.

###`.edges`

ver: 0.3.0, type: object

Edge buffer, for read only.

###`.addEdge(startStateName, endStateName, load)`

ver: 0.3.0, chainable, **static**

Assigns `load` to the transition between `startStateName` and `endStateName`. Subsequent calls to `.addEdge()` with the same start and end names overwrite the associated load.

- `startStateName` (string): Name of the state in which the transition starts
- `endsStateName` (string): Name of the state in which the transition ends
- `load` (*): Data assigned to transition edge

####Example

```javascript
var sm = sntls.StateMatrix.create()
    .addEdge('home', 'work', 'bus');
```

###`.getLoad(startStateName, endStateName)`

ver: 0.3.0, returns *

Retrieves the load associated with the transition specified by `startStateName` and `endStateName`, or `undefined` when no load is assigned to the transition.

- `startStateName` (string): Name of the state in which the transition starts
- `endsStateName` (string): Name of the state in which the transition ends

####Example
```javascript
sm.getLoad('home', 'work') // 'bus'
```
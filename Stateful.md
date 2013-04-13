Behavior that makes a class stateful by allowing for multiple layers of orthogonal state matrices. Transitions in those matrices get associated with methods of the class.

###`.initStateful()`

ver: 0.3.0, chainable (from ver 0.3.2)

Initializes stateful instance by assigning default states for each layer as the current state (see below).

###`.currentStates`

ver: 0.3.0, type: `sntls.Collection`

Collection holding names current states of each state layer added to the class. Key: name of state layer, value: name of current state for that layer.

###`.currentState(layerName)`

ver: 0.3.2, returns string

Retrieves the current state name set on the instance for the specified state layer.

###`.addStateLayer(layerName, stateMatrix, defaultState)`

ver: 0.3.0, chainable, **static**

Adds an independent state layer to the class.

- `layerName` (string): Name of state layer. Layer will be referenced by this name when accessing or changing instance states.
- `stateMatrix` (`sntls.StateMatrix`): State matrix instance. Load in this state matrix represents method names for the stateful class.
- `defaultState` (string): Default state for this layer.

####Example

The following example features a stateful class, demonstrating the use of `.addStateLayer()` as well as `.initStateful()`.

```javascript
var MyStateful = troop.Base.extend()
    .addTrait(sntls.Stateful)
    .addStateLayer(
        'openClose',
        sntls.StateMatrix.create()
            .addEdge('open', 'closed', 'open') // MyStateful.open()
            .addEdge('closed', 'open', 'close'), // MyStateful.close()
        'closed' // default state
    )
    .addMethod({
        init: function () {
            this.initStateful();
        },
        open: function () { alert("Opening..."); },
        close: function () { alert("Closing..."); }
    });
```

###`.changeStateTo(stateName, layerName)`

ver: 0.3.0, chainable

Changes state on stateful instance from current state to destination state and calls the method associated with the transition. The method receives no arguments, but is able to prevent the transition by returning `false`.

- `stateName` (string): Name of destination state.
- `layerName` (string): Name of selected state layer.

####Example

Using the previous example, this demonstrates a state change:

```javascript
var myStateful = MyStateful.create();
myStateful.currentState('openClose') // 'closed', default state for this layer
myStateful.changeStateTo('open', 'openClose') // alerts "Opening..."
```
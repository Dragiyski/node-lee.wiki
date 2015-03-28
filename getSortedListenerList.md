# getSortedListenerList

Returns the listeners for specified event in topological order or the order in which they will be executed by ``emitSeries``.

## Usage

```javascript
emitter.getSortedListenerList(event);
```

## Arguments

| Argument | Type | Required | Description |
|----------|------|:--------:|-------------|
| event | string | ✓ | The name of the event. |

## Return

Returns an array containing listener functions in topological order.

## Exceptions

* The method throws ``ReferenceError`` if current graph is not dependency graph, e.g. it has cycles. To distinguish between ``ReferenceError`` thrown by bug and intentionally, intentional ``ReferenceError`` will have code equal to ``CIRCULAR_REFERENCE`` string.

## Remarks

The functions returned can be called one after another. However if some function returns a promise, it is not clear if we can continue with the next function or wait a promise to resolve first. The method ``emitSeries`` uses that order to execute functions.
Returns a snapshot list of dependencies for specified listener in context of specified event.

## Usage

```javascript
emitter.getGroupedListenerList(event);
```

## Arguments

| Argument | Type | Required | Description |
|----------|------|:--------:|-------------|
| event | string | ✓ | The name of the event. |
| listener | function | ✓ | The listener function. |

## Return

Returns an array of listener functions on which specified listener depends. If specified event is not registered with this emitter or specified listener is not found for specified event an empty array is returned.

If a listener is not a function then empty array is returned.

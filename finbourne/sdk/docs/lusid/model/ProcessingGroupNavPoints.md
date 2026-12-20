# ProcessingGroupNavPoints

The NAV points of a Processing Group in a window, each with the members due at it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **processing_group_id** | **str** | Optional | The internal identifier of the Processing Group, which does not change while the group exists and is not reused by a group deleted and created again with the same scope and code. Runs and history are keyed on it. |
| **values** | [List[ProcessingGroupNavPoint]](ProcessingGroupNavPoint.md) | Optional | The NAV points in the window, in order, each with the members due at it. |
| **runs_from** | **datetime** | Optional | The instant the Processing Group runs from: when it was created, or when its schedule, time zone, date exceptions, extra NAV points, member overrides, fund list, list exception filter, workflow or run-as user last changed. A scheduled run starts no NAV point before it. The read still returns earlier NAV points, which can be started by hand. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ProcessingGroupNavPoints import ProcessingGroupNavPoints

instance = ProcessingGroupNavPoints(
    processing_group_id="...",  # optional — The internal identifier of the Processing Group, which does not change while the group exists and is not reused by a group deleted and created again with the same scope and code. Runs and history are keyed on it.
    values=[],  # optional — The NAV points in the window, in order, each with the members due at it.
    runs_from=datetime.now()  # optional — The instant the Processing Group runs from: when it was created, or when its schedule, time zone, date exceptions, extra NAV points, member overrides, fund list, list exception filter, workflow or run-as user last changed. A scheduled run starts no NAV point before it. The read still returns earlier NAV points, which can be started by hand.
)
```

- [ProcessingGroupNavPoint](ProcessingGroupNavPoint.md) — used in `values`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


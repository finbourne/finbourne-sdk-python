# RecInstanceSummary

A lightweight view of the rec instance, nested on each result set. It carries the instance-level  status, which is how a result set surfaces the instance's running/locked state to the dashboard.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | [RecInstanceId](RecInstanceId.md) | Required | *No description available.* |
| **rec_definition_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **rec_definition_display_name** | **str** | Required | The display name of the rec definition the rec was instantiated for, as it stood as-at instantiation. Not re-synchronised if the definition is later renamed. |
| **as_at_instantiated** | **datetime** | Required | The asAt datetime at which the instance was first created. |
| **status** | **str** | Required | The instance-level lifecycle rollup. Available values: Running, Failures, ReviewAndApproval, AllApproved, Locked. |
| **as_at_locked** | **datetime** | Optional | The wall-clock time the lock action was performed. Null when the instance has not been locked. |
| **current_user_capabilities** | [Dict[str, RecCapability]](RecCapability.md) | Required | The lifecycle transitions that the calling user can try on the instance, keyed by name: reRun, lock and unlock. Every key is always present. Evaluated for the calling user at the asAt of the response, so it cannot be filtered or sorted on. The transition endpoint checks the gates again. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecInstanceSummary import RecInstanceSummary

instance = RecInstanceSummary(
    id=RecInstanceId(...),  # required
    rec_definition_id=ResourceId(...),  # required
    rec_definition_display_name="...",  # required — The display name of the rec definition the rec was instantiated for, as it stood as-at instantiation. Not re-synchronised if the definition is later renamed.
    as_at_instantiated=datetime.now(),  # required — The asAt datetime at which the instance was first created.
    status="...",  # required — The instance-level lifecycle rollup. Available values: Running, Failures, ReviewAndApproval, AllApproved, Locked.
    as_at_locked=datetime.now(),  # optional — The wall-clock time the lock action was performed. Null when the instance has not been locked.
    current_user_capabilities=RecCapability(...)  # required — The lifecycle transitions that the calling user can try on the instance, keyed by name: reRun, lock and unlock. Every key is always present. Evaluated for the calling user at the asAt of the response, so it cannot be filtered or sorted on. The transition endpoint checks the gates again.
)
```


## Related Models

- [RecInstanceId](RecInstanceId.md)
- [ResourceId](ResourceId.md)
- [RecCapability](RecCapability.md) — used in `current_user_capabilities`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


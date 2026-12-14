# AlertSnoozeRequest

How long to silence an alert, and its rule on its instance, for.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **until** | **datetime** | Required | The instant the snooze ends. Must be in the future and at most 30 days away. |
| **note** | **str** | Optional | Why the alert was snoozed, shown beside it. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.AlertSnoozeRequest import AlertSnoozeRequest

instance = AlertSnoozeRequest(
    until=datetime.now(),  # required — The instant the snooze ends. Must be in the future and at most 30 days away.
    note="..."  # optional — Why the alert was snoozed, shown beside it.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


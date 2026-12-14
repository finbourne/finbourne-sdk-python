# AlertSnoozeResponse

A snooze on an alert. Active while Until is in the future.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **until** | **datetime** | Required | *No description available.* |
| **at** | **datetime** | Required | *No description available.* |
| **by** | **str** | Required | *No description available.* |
| **note** | **str** | Optional | *No description available.* |
| **active** | **bool** | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.AlertSnoozeResponse import AlertSnoozeResponse

instance = AlertSnoozeResponse(
    until=datetime.now(),  # required
    at=datetime.now(),  # required
    by="...",  # required
    note="...",  # optional
    active=True  # required
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# AlertActionResponse

Who took an action on an alert, when, and the note they left.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **at** | **datetime** | Required | *No description available.* |
| **by** | **str** | Required | *No description available.* |
| **note** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.AlertActionResponse import AlertActionResponse

instance = AlertActionResponse(
    at=datetime.now(),  # required
    by="...",  # required
    note="..."  # optional
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


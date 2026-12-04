# SetExternalDealingEstimatesCompletenessRequest

A declaration that the external dealing estimates of the fund named in the route are complete, or not, at a dealing point, made without resending any of them.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **dealing_point** | **datetime** | Required | *No description available.* |
| **complete** | **bool** | Required | *No description available.* |
| **source_system** | **str** | Optional | *No description available.* |
| **reason** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SetExternalDealingEstimatesCompletenessRequest import SetExternalDealingEstimatesCompletenessRequest

instance = SetExternalDealingEstimatesCompletenessRequest(
    dealing_point=datetime.now(),  # required
    complete=True,  # required
    source_system="...",  # optional
    reason="..."  # optional
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


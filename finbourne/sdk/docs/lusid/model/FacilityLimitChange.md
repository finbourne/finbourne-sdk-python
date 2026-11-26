# FacilityLimitChange

A change to a Facility's committed limit: the limit in force from a date until the next change.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **effective_from** | **datetime** | Required | *No description available.* |
| **limit** | **float** | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FacilityLimitChange import FacilityLimitChange

instance = FacilityLimitChange(
    effective_from=datetime.now(),  # required
    limit=0.0  # required
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


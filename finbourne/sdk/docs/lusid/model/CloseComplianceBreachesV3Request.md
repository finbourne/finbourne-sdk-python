# CloseComplianceBreachesV3Request

Closes several compliance breaches, reporting the ones that could not be closed.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **ids** | [List[ResourceId]](ResourceId.md) | Required | *No description available.* |
| **reason** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.CloseComplianceBreachesV3Request import CloseComplianceBreachesV3Request

instance = CloseComplianceBreachesV3Request(
    ids=[],  # required
    reason="..."  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


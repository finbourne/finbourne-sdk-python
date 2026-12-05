# RecCapability

One operation that the calling user can try on a rec entity, with each of its two gates reported separately.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **permitted_by_status** | **bool** | Required | True if the state of the rec permits the operation. The state can change before the caller tries the operation. |
| **permitted_by_entitlement** | **bool** | Required | True if the calling user holds the entitlement action for the operation. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecCapability import RecCapability

instance = RecCapability(
    permitted_by_status=True,  # required — True if the state of the rec permits the operation. The state can change before the caller tries the operation.
    permitted_by_entitlement=True  # required — True if the calling user holds the entitlement action for the operation.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


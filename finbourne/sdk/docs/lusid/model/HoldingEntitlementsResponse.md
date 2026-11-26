# HoldingEntitlementsResponse

The holding entitlements that were upserted, and the failures for those that could not be.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **values** | [Dict[str, HoldingEntitlement]](HoldingEntitlement.md) | Optional | The collection of successfully upserted entitlements |
| **failed** | [Dict[str, ErrorDetail]](ErrorDetail.md) | Optional | The collection of error information for entitlements that could not be upserted |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.HoldingEntitlementsResponse import HoldingEntitlementsResponse

instance = HoldingEntitlementsResponse(
    values=HoldingEntitlement(...),  # optional — The collection of successfully upserted entitlements
    failed=ErrorDetail(...)  # optional — The collection of error information for entitlements that could not be upserted
)
```


## Related Models

- [HoldingEntitlement](HoldingEntitlement.md) — used in `values`
- [ErrorDetail](ErrorDetail.md) — used in `failed`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


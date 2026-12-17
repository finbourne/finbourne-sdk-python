# PortfolioHoldingEntitlementRequest

A holding entitlement to create or update, with the portfolio it belongs to.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **holding_entitlement** | [HoldingEntitlementRequest](HoldingEntitlementRequest.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PortfolioHoldingEntitlementRequest import PortfolioHoldingEntitlementRequest

instance = PortfolioHoldingEntitlementRequest(
    portfolio_id=ResourceId(...),  # required
    holding_entitlement=HoldingEntitlementRequest(...)  # required
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [HoldingEntitlementRequest](HoldingEntitlementRequest.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


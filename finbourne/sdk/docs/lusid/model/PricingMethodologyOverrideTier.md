# PricingMethodologyOverrideTier

The stored spread tier a fund manager chose to swing a valuation point's dealing price by.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **tier_index** | **int** | Required | The tier&#39;s position, counted from zero, among the outflow tiers for a Bid decision or the inflow tiers for an Offer decision, on the pricing methodology in force at the valuation point. |
| **lower_bound_exclusive** | **float** | Required | The tier&#39;s lower bound when the decision was taken. |
| **upper_bound_inclusive** | **float** | Optional | The tier&#39;s upper bound when the decision was taken. Absent for an unbounded tier. |
| **bps** | **float** | Required | The tier&#39;s spread when the decision was taken, in basis points. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PricingMethodologyOverrideTier import PricingMethodologyOverrideTier

instance = PricingMethodologyOverrideTier(
    tier_index=0,  # required — The tier&#39;s position, counted from zero, among the outflow tiers for a Bid decision or the inflow tiers for an Offer decision, on the pricing methodology in force at the valuation point.
    lower_bound_exclusive=0.0,  # required — The tier&#39;s lower bound when the decision was taken.
    upper_bound_inclusive=0.0,  # optional — The tier&#39;s upper bound when the decision was taken. Absent for an unbounded tier.
    bps=0.0  # required — The tier&#39;s spread when the decision was taken, in basis points.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


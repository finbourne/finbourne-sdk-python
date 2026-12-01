# PricingMethodologyOverride

The fund manager's override a share class's dealing price follows instead of the pricing methodology's proposal,  and who made it when.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **decision** | **str** | Required | The basis the dealing price is published on: Mid, Bid or Offer. Under a Stored spread source the spread for Bid or Offer is the stored tier the override chooses or, for an approval, the tier the engine&#39;s proposal to that side matched, whatever the net cashflow is afterwards. Under a Market spread source Bid or Offer reads that side&#39;s price including notional dealing costs, which every active NAV type&#39;s valuation recipe must publish. |
| **reason** | **str** | Optional | Why the fund manager overrode the methodology&#39;s decision. Null when the fund manager approved the engine&#39;s proposal without giving a reason. |
| **user** | **str** | Optional | The user who made the override. |
| **timestamp** | **datetime** | Required | When the override was made. |
| **net_cashflow** | **float** | Optional | The fund&#39;s net dealing cashflow the decision was taken on, in the fund currency, read as at the override&#39;s timestamp. An inflow is positive and an outflow negative. A net that moves within its swing tier leaves the decision standing, so this can differ from the audit&#39;s current netCashflow, and both are kept on the final valuation point. Null when the swing policy approves automatically, or the decision was taken before the net was recorded. |
| **tier** | [PricingMethodologyOverrideTier](PricingMethodologyOverrideTier.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PricingMethodologyOverride import PricingMethodologyOverride

instance = PricingMethodologyOverride(
    decision="...",  # required — The basis the dealing price is published on: Mid, Bid or Offer. Under a Stored spread source the spread for Bid or Offer is the stored tier the override chooses or, for an approval, the tier the engine&#39;s proposal to that side matched, whatever the net cashflow is afterwards. Under a Market spread source Bid or Offer reads that side&#39;s price including notional dealing costs, which every active NAV type&#39;s valuation recipe must publish.
    reason="...",  # optional — Why the fund manager overrode the methodology&#39;s decision. Null when the fund manager approved the engine&#39;s proposal without giving a reason.
    user="...",  # optional — The user who made the override.
    timestamp=datetime.now(),  # required — When the override was made.
    net_cashflow=0.0,  # optional — The fund&#39;s net dealing cashflow the decision was taken on, in the fund currency, read as at the override&#39;s timestamp. An inflow is positive and an outflow negative. A net that moves within its swing tier leaves the decision standing, so this can differ from the audit&#39;s current netCashflow, and both are kept on the final valuation point. Null when the swing policy approves automatically, or the decision was taken before the net was recorded.
    tier=PricingMethodologyOverrideTier(...)  # optional
)
```

- [PricingMethodologyOverrideTier](PricingMethodologyOverrideTier.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


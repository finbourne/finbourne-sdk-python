# SideHoldingNotPriced

A holding that the bid or offer side of a valuation point could not price, and why.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **side** | **str** | Required | The side that could not be priced for the holding: Bid or Offer. |
| **instrument** | **str** | Required | The holding&#39;s instrument, as its LUSID instrument id. |
| **units** | **float** | Required | The units held. |
| **rule_stack** | **str** | Required | The recipe&#39;s market rules the side&#39;s price was looked for in: bidMarketRules or offerMarketRules. |
| **reason** | **str** | Required | Why the side could not be priced for the holding, naming the market data that was missing. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SideHoldingNotPriced import SideHoldingNotPriced

instance = SideHoldingNotPriced(
    side="...",  # required — The side that could not be priced for the holding: Bid or Offer.
    instrument="...",  # required — The holding&#39;s instrument, as its LUSID instrument id.
    units=0.0,  # required — The units held.
    rule_stack="...",  # required — The recipe&#39;s market rules the side&#39;s price was looked for in: bidMarketRules or offerMarketRules.
    reason="..."  # required — Why the side could not be priced for the holding, naming the market data that was missing.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


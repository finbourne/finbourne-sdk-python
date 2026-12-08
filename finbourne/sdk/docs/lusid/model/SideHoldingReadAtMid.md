# SideHoldingReadAtMid

Market data a holding depends on that the bid or offer side of a valuation point read at its mid value, and why.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **side** | **str** | Required | The side that read the mid value: Bid or Offer. |
| **instrument** | **str** | Required | The holding&#39;s instrument, as its LUSID instrument id. |
| **units** | **float** | Required | The units held. |
| **market_data** | **str** | Required | The market data the side read at its mid value. |
| **reason** | **str** | Required | Why the side read it at mid. UseMidPolicy: an instrument price the side&#39;s market rules did not find, taken from mid because the recipe&#39;s missing price policy for the side is UseMid. StackRuleOnMid: an instrument price found by a rule in the side&#39;s market rules that itself reads the mid field; stackRule says which. SpreadDerived: an instrument price derived from the mid price and a half spread (mid to one side) that a rule of quote type Spread in the side&#39;s market rules found; spread says how much. |
| **market_value** | **float** | Optional | The holding&#39;s market value on that side, in the fund&#39;s currency. Absent when the side did not value the holding. |
| **stack_rule** | **int** | Optional | The position, counted from one, of the rule in the side&#39;s market rules that read the mid field. Absent unless the reason is StackRuleOnMid. |
| **spread** | **float** | Optional | The half spread (mid to one side) the side&#39;s price was derived with, as a fraction of the mid price: 0.005 is 0.5%, taken off the mid price on the bid side and added to it on the offer side. Absent unless the reason is SpreadDerived. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SideHoldingReadAtMid import SideHoldingReadAtMid

instance = SideHoldingReadAtMid(
    side="...",  # required — The side that read the mid value: Bid or Offer.
    instrument="...",  # required — The holding&#39;s instrument, as its LUSID instrument id.
    units=0.0,  # required — The units held.
    market_data="...",  # required — The market data the side read at its mid value.
    reason="...",  # required — Why the side read it at mid. UseMidPolicy: an instrument price the side&#39;s market rules did not find, taken from mid because the recipe&#39;s missing price policy for the side is UseMid. StackRuleOnMid: an instrument price found by a rule in the side&#39;s market rules that itself reads the mid field; stackRule says which. SpreadDerived: an instrument price derived from the mid price and a half spread (mid to one side) that a rule of quote type Spread in the side&#39;s market rules found; spread says how much.
    market_value=0.0,  # optional — The holding&#39;s market value on that side, in the fund&#39;s currency. Absent when the side did not value the holding.
    stack_rule=0,  # optional — The position, counted from one, of the rule in the side&#39;s market rules that read the mid field. Absent unless the reason is StackRuleOnMid.
    spread=0.0  # optional — The half spread (mid to one side) the side&#39;s price was derived with, as a fraction of the mid price: 0.005 is 0.5%, taken off the mid price on the bid side and added to it on the offer side. Absent unless the reason is SpreadDerived.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


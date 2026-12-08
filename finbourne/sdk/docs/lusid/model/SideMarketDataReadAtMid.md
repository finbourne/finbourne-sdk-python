# SideMarketDataReadAtMid

A curve, volatility surface or yield or rate quote that the bid or offer side of a valuation point read at its mid  value, listed once for the side.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **side** | **str** | Required | The side that read the mid value: Bid or Offer. |
| **market_data** | **str** | Required | The curve, volatility surface or yield or rate quote the side read at its mid value. |
| **reason** | **str** | Required | Why the side read it at mid. CurveOrSurfaceNotInStack: a curve or volatility surface that no rule in the side&#39;s market rules matches. YieldOrRateQuoteNotInStack: a yield or rate quote that no rule in the side&#39;s market rules matches. |
| **holdings** | **int** | Required | How many of the fund&#39;s holdings depend on it on that side. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SideMarketDataReadAtMid import SideMarketDataReadAtMid

instance = SideMarketDataReadAtMid(
    side="...",  # required — The side that read the mid value: Bid or Offer.
    market_data="...",  # required — The curve, volatility surface or yield or rate quote the side read at its mid value.
    reason="...",  # required — Why the side read it at mid. CurveOrSurfaceNotInStack: a curve or volatility surface that no rule in the side&#39;s market rules matches. YieldOrRateQuoteNotInStack: a yield or rate quote that no rule in the side&#39;s market rules matches.
    holdings=0  # required — How many of the fund&#39;s holdings depend on it on that side.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# SpreadCurveReference

Names a stored spread curve (complex market data of type SpreadCurveData) to add to the rates curve that a  market data rule selects, and how much of it to add. Valuation and risk are then computed on the sum, for  the instruments the rule applies to.  The spread curve is found like any other complex market data: by market asset and scope, with the supplier,  price source and quote interval of the rule, latest effective date on or before the valuation date.  If it cannot be found, the valuation of the instruments the rule applies to fails. The curve the rule selects  is never used without its spread curves.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **market_asset** | **str** | Required | The market asset the spread curve is stored under, for example \&quot;Spread/USD/CORP-A\&quot;. |
| **data_scope** | **str** | Optional | The scope the spread curve is stored in. Optional and, if omitted, the data scope of the rule is used. |
| **scale** | **float** | Optional | A multiplier applied to every spread of the curve before it is added. Optional and, if omitted, 1.  A scale of -1 subtracts the spread curve. It cannot be zero. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SpreadCurveReference import SpreadCurveReference

instance = SpreadCurveReference(
    market_asset="...",  # required — The market asset the spread curve is stored under, for example \&quot;Spread/USD/CORP-A\&quot;.
    data_scope="...",  # optional — The scope the spread curve is stored in. Optional and, if omitted, the data scope of the rule is used.
    scale=0.0  # optional — A multiplier applied to every spread of the curve before it is added. Optional and, if omitted, 1.  A scale of -1 subtracts the spread curve. It cannot be zero.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# FeeHoldingContribution

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **lusid_instrument_id** | **str** | Required | The LUSID instrument identifier of the holding. |
| **sub_holding_key** | **str** | Optional | The holding&#39;s sub-holding keys as comma-separated key&#x3D;value pairs, or null when it has none. |
| **measure** | **str** | Required | The measure read from the holding, MarketValue or NotionalExposure, prefixed with &#39;Previous.&#39; when read at the previous valuation point. |
| **amount** | **float** | Optional | What the holding contributed to the calculation base, in the fund currency. For a share class fee this is the class&#39;s capital-ratio share of the holding&#39;s value. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FeeHoldingContribution import FeeHoldingContribution

instance = FeeHoldingContribution(
    lusid_instrument_id="...",  # required — The LUSID instrument identifier of the holding.
    sub_holding_key="...",  # optional — The holding&#39;s sub-holding keys as comma-separated key&#x3D;value pairs, or null when it has none.
    measure="...",  # required — The measure read from the holding, MarketValue or NotionalExposure, prefixed with &#39;Previous.&#39; when read at the previous valuation point.
    amount=0.0  # optional — What the holding contributed to the calculation base, in the fund currency. For a share class fee this is the class&#39;s capital-ratio share of the holding&#39;s value.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


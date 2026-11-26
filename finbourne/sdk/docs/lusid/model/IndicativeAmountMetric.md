# IndicativeAmountMetric

The amount a seed amount has grown to by the end of each period of the grid: the seed amount multiplied by  one plus the return since the start of the requested range, geometrically linking the period returns, or  by one plus the return over a window looking back from each period when one is given.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **seed_amount** | **str** | Required | *No description available.* |
| **window** | [ReturnsMetricWindow](ReturnsMetricWindow.md) | Optional | *No description available.* |
| **type** | **str** | Required | Available values: Return, IndicativeAmount, Volatility. |
| **alias** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.IndicativeAmountMetric import IndicativeAmountMetric

instance = IndicativeAmountMetric(
    seed_amount="...",  # required
    window=ReturnsMetricWindow(...),  # optional
    type="...",  # required — Available values: Return, IndicativeAmount, Volatility.
    alias="..."  # optional
)
```

- [ReturnsMetricWindow](ReturnsMetricWindow.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


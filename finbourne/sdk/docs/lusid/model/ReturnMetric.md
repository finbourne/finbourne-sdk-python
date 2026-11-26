# ReturnMetric

The rate of return over each period of the grid, or over a window looking back from each period when  one is given.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **window** | [ReturnsMetricWindow](ReturnsMetricWindow.md) | Optional | *No description available.* |
| **type** | **str** | Required | Available values: Return, IndicativeAmount, Volatility. |
| **alias** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ReturnMetric import ReturnMetric

instance = ReturnMetric(
    window=ReturnsMetricWindow(...),  # optional
    type="...",  # required — Available values: Return, IndicativeAmount, Volatility.
    alias="..."  # optional
)
```


## Related Models

- [ReturnsMetricWindow](ReturnsMetricWindow.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


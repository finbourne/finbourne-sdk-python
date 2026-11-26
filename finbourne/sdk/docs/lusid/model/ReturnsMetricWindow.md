# ReturnsMetricWindow

The window a metric looks back over from each period of the grid, such as the last three months or the  time since inception, and how the metric is reported over it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **lookback** | **str** | Required | *No description available.* |
| **allow_partial** | **bool** | Optional | *No description available.* |
| **annualised** | **bool** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ReturnsMetricWindow import ReturnsMetricWindow

instance = ReturnsMetricWindow(
    lookback="...",  # required
    allow_partial=True,  # optional
    annualised=True  # optional
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


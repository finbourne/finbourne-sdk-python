# ReturnsMetric

Base class for a metric requested from the aggregated-returns (TWR) endpoint, measured over each period of  the grid (the grid granularity is set on the request via Period, not per metric). Polymorphic by type;  each supported type has a corresponding inherited class carrying the inputs only that metric takes.

## oneOf Type

`ReturnsMetric` can be one of the following types:

* [IndicativeAmountMetric](./IndicativeAmountMetric.md)
* [ReturnMetric](./ReturnMetric.md)
* [VolatilityMetric](./VolatilityMetric.md)

## Usage

### Creating from a compatible type

```python
from finbourne.sdk.services.lusid.models.ReturnsMetric import ReturnsMetric

# Construct using any of the compatible types above
indicative_amount_metric_instance = lusid.models.indicative_amount_metric.IndicativeAmountMetric(
                        seed_amount = '', 
                        window = lusid.models.returns_metric_window.ReturnsMetricWindow(
                            lookback = '', 
                            allow_partial = True, 
                            annualised = True, ), 
                        type = '', 
                        alias = '', )

instance = ReturnsMetric(indicative_amount_metric_instance)
```

## Related Models

- [IndicativeAmountMetric](./IndicativeAmountMetric.md)
- [ReturnMetric](./ReturnMetric.md)
- [VolatilityMetric](./VolatilityMetric.md)

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


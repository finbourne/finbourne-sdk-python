# ClosedPeriodCutOffs

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **as_at_closed** | **datetime** | Optional | The asAt closed datetime for the Closed Period |
| **holdings_as_at_closed_override** | **datetime** | Optional | The optional AsAtClosed Override to use for building holdings in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used. |
| **valuation_as_at_closed_override** | **datetime** | Optional | The optional AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ClosedPeriodCutOffs import ClosedPeriodCutOffs

instance = ClosedPeriodCutOffs(
    as_at_closed=datetime.now(),  # optional — The asAt closed datetime for the Closed Period
    holdings_as_at_closed_override=datetime.now(),  # optional — The optional AsAtClosed Override to use for building holdings in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used.
    valuation_as_at_closed_override=datetime.now()  # optional — The optional AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


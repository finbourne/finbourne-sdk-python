# RecloseClosedPeriodRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **as_at_closed** | **datetime** | Required | The new asAt closed datetime for the Closed Period. It must not be earlier than the current one, nor later than the latest asAt in LUSID. |
| **holdings_as_at_closed_override** | **datetime** | Optional | The new AsAtClosed Override to use for building holdings in the Closed Period. If not specified, holdings use the AsAtClosed. The cut-off holdings read at must not move earlier, so leaving out an existing override is only valid if the AsAtClosed covers it. |
| **valuation_as_at_closed_override** | **datetime** | Optional | The new AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, valuations use the AsAtClosed. The cut-off valuations read at must not move earlier, so leaving out an existing override is only valid if the AsAtClosed covers it. |
| **reason** | **str** | Optional | An optional reason for the re-close, stored on every version of every Closed Period it changes. |
| **preview** | **bool** | Optional | When true, returns the changes the re-close would make without making them. Defaults to false. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecloseClosedPeriodRequest import RecloseClosedPeriodRequest

instance = RecloseClosedPeriodRequest(
    as_at_closed=datetime.now(),  # required — The new asAt closed datetime for the Closed Period. It must not be earlier than the current one, nor later than the latest asAt in LUSID.
    holdings_as_at_closed_override=datetime.now(),  # optional — The new AsAtClosed Override to use for building holdings in the Closed Period. If not specified, holdings use the AsAtClosed. The cut-off holdings read at must not move earlier, so leaving out an existing override is only valid if the AsAtClosed covers it.
    valuation_as_at_closed_override=datetime.now(),  # optional — The new AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, valuations use the AsAtClosed. The cut-off valuations read at must not move earlier, so leaving out an existing override is only valid if the AsAtClosed covers it.
    reason="...",  # optional — An optional reason for the re-close, stored on every version of every Closed Period it changes.
    preview=True  # optional — When true, returns the changes the re-close would make without making them. Defaults to false.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# SettlementConfigurationTolerance

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **absolute_amount** | **float** | Optional | The largest difference tolerated, as an amount in the settlement currency. Must not be negative. |
| **percentage** | **float** | Optional | The largest difference tolerated, as a fraction of the amount due, so that 0.0001 is 0.01%. Must be between 0 and 1. |
| **difference_movement_name** | **str** | Optional | The movement name on the journal entry line that books a difference within the tolerance. Required if either the absolute amount or the percentage is greater than zero. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SettlementConfigurationTolerance import SettlementConfigurationTolerance

instance = SettlementConfigurationTolerance(
    absolute_amount=0.0,  # optional — The largest difference tolerated, as an amount in the settlement currency. Must not be negative.
    percentage=0.0,  # optional — The largest difference tolerated, as a fraction of the amount due, so that 0.0001 is 0.01%. Must be between 0 and 1.
    difference_movement_name="..."  # optional — The movement name on the journal entry line that books a difference within the tolerance. Required if either the absolute amount or the percentage is greater than zero.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


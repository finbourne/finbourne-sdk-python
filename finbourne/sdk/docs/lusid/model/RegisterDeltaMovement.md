# RegisterDeltaMovement

A register balance delta one of a transaction type's movements carries, as the engine books it, named by that movement.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **key** | **str** | Required | The holding property key of the register balance, for example PaidInCapital or UncalledCommitment. |
| **direction** | **str** | Required | The direction the balance moves in when the type is booked, the movement&#39;s own direction folded into the delta&#39;s. Available values: Increase, Decrease. |
| **source** | **str** | Required | The movement figure the delta moves the balance by. Available values: Amount, Units, PortfolioAmount, ProportionOfBalance, PortfolioAmountAtAverageRate. |
| **movement_name** | **str** | Optional | The name of the movement that carries the delta. |
| **side** | **str** | Required | The side of the movement that carries the delta. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RegisterDeltaMovement import RegisterDeltaMovement

instance = RegisterDeltaMovement(
    key="...",  # required — The holding property key of the register balance, for example PaidInCapital or UncalledCommitment.
    direction="...",  # required — The direction the balance moves in when the type is booked, the movement&#39;s own direction folded into the delta&#39;s. Available values: Increase, Decrease.
    source="...",  # required — The movement figure the delta moves the balance by. Available values: Amount, Units, PortfolioAmount, ProportionOfBalance, PortfolioAmountAtAverageRate.
    movement_name="...",  # optional — The name of the movement that carries the delta.
    side="..."  # required — The side of the movement that carries the delta.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


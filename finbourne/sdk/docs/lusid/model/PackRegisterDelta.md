# PackRegisterDelta

A register balance delta: a partners' capital balance, the direction it moves in once booked and the figure it moves by.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **key** | **str** | Required | The holding property key of the register balance, for example PaidInCapital or UncalledCommitment. |
| **direction** | **str** | Required | The direction the balance moves in when the type is booked, the movement&#39;s own direction folded into the delta&#39;s. Available values: Increase, Decrease. |
| **source** | **str** | Required | The movement figure the delta moves the balance by. Available values: Amount, Units, PortfolioAmount, ProportionOfBalance, PortfolioAmountAtAverageRate. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PackRegisterDelta import PackRegisterDelta

instance = PackRegisterDelta(
    key="...",  # required — The holding property key of the register balance, for example PaidInCapital or UncalledCommitment.
    direction="...",  # required — The direction the balance moves in when the type is booked, the movement&#39;s own direction folded into the delta&#39;s. Available values: Increase, Decrease.
    source="..."  # required — The movement figure the delta moves the balance by. Available values: Amount, Units, PortfolioAmount, ProportionOfBalance, PortfolioAmountAtAverageRate.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


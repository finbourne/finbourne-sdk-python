# AccruedFeeLine

A management fee accrued to one partner that the run left to its accrual rather than pooling.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **investor_record_id** | **str** | Optional | The partner the fee was accrued to, when the accrual names one. |
| **amount** | **float** | Required | The fee accrued to the partner, as the journal debits it. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AccruedFeeLine import AccruedFeeLine

instance = AccruedFeeLine(
    investor_record_id="...",  # optional — The partner the fee was accrued to, when the accrual names one.
    amount=0.0  # required — The fee accrued to the partner, as the journal debits it.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


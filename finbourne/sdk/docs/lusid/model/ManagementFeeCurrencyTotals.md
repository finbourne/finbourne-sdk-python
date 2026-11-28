# ManagementFeeCurrencyTotals

The management fee totals over the partners charged in one currency.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **currency** | **str** | Required | The currency these totals are in. |
| **gross** | **float** | Required | The fee before offsets, rounded to the minor unit of the currency the fee is charged in. |
| **offset** | **float** | Required | The offset applied to the fee. |
| **net** | **float** | Required | The fee after offsets. |
| **carried_forward** | **float** | Required | Offset in excess of the fee, carried forward to the next period. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ManagementFeeCurrencyTotals import ManagementFeeCurrencyTotals

instance = ManagementFeeCurrencyTotals(
    currency="...",  # required — The currency these totals are in.
    gross=0.0,  # required — The fee before offsets, rounded to the minor unit of the currency the fee is charged in.
    offset=0.0,  # required — The offset applied to the fee.
    net=0.0,  # required — The fee after offsets.
    carried_forward=0.0  # required — Offset in excess of the fee, carried forward to the next period.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


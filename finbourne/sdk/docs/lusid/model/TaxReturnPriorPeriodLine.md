# TaxReturnPriorPeriodLine

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **period_id** | **str** | Optional | The label of the earlier period the line is for. |
| **line_a** | **float** | Optional | Line A of the earlier period as its records now give it, less line A as filed, less any part an earlier return already carried. |
| **line_d** | **float** | Optional | The deemed-disposal instalments of the earlier period as its records now give them, less those filed, less any part an earlier return already carried. |
| **line_lr** | **float** | Optional | Line LR of the earlier period as its records now give it, less line LR as filed, less any part an earlier return already carried. |
| **total** | **float** | Optional | The sum of the line A, line D and line LR differences for the earlier period. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxReturnPriorPeriodLine import TaxReturnPriorPeriodLine

instance = TaxReturnPriorPeriodLine(
    period_id="...",  # optional — The label of the earlier period the line is for.
    line_a=0.0,  # optional — Line A of the earlier period as its records now give it, less line A as filed, less any part an earlier return already carried.
    line_d=0.0,  # optional — The deemed-disposal instalments of the earlier period as its records now give them, less those filed, less any part an earlier return already carried.
    line_lr=0.0,  # optional — Line LR of the earlier period as its records now give it, less line LR as filed, less any part an earlier return already carried.
    total=0.0  # optional — The sum of the line A, line D and line LR differences for the earlier period.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


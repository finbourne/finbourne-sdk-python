# TaxTakeOnSignOffRequest

A request to sign off a chargeable gains take-on: the take-on date and the asAt of the reconciliation that was read.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **effective_at** | **datetime** | Required | The take-on date to sign off. |
| **as_at** | **datetime** | Required | The asAt of the reconciliation that was read and is being signed off, as returned by GetTaxTakeOnReconciliation. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxTakeOnSignOffRequest import TaxTakeOnSignOffRequest

instance = TaxTakeOnSignOffRequest(
    effective_at=datetime.now(),  # required — The take-on date to sign off.
    as_at=datetime.now()  # required — The asAt of the reconciliation that was read and is being signed off, as returned by GetTaxTakeOnReconciliation.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


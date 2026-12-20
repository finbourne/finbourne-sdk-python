# TaxTakeOnReconciliationResponse

The reconciliation of a chargeable gains take-on: what LUSID holds against the take-on as loaded, one row for each check.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **effective_at** | **datetime** | Optional | The take-on date the reconciliation was read at. |
| **as_at** | **datetime** | Optional | The asAt the reconciliation was read at. |
| **is_company** | **bool** | Optional | True when the Fund is a company, so the checks cover each of its member funds within the return. |
| **summary** | [TaxTakeOnCheckSummary](TaxTakeOnCheckSummary.md) | Optional | *No description available.* |
| **checks** | [List[TaxTakeOnCheckRow]](TaxTakeOnCheckRow.md) | Optional | The checks, one row for each item compared. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxTakeOnReconciliationResponse import TaxTakeOnReconciliationResponse

instance = TaxTakeOnReconciliationResponse(
    fund_id=ResourceId(...),  # optional
    effective_at=datetime.now(),  # optional — The take-on date the reconciliation was read at.
    as_at=datetime.now(),  # optional — The asAt the reconciliation was read at.
    is_company=True,  # optional — True when the Fund is a company, so the checks cover each of its member funds within the return.
    summary=TaxTakeOnCheckSummary(...),  # optional
    checks=[]  # optional — The checks, one row for each item compared.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [TaxTakeOnCheckSummary](TaxTakeOnCheckSummary.md)
- [TaxTakeOnCheckRow](TaxTakeOnCheckRow.md) — used in `checks`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# TaxTakeOnSignOffDetails

The sign-off of a chargeable gains take-on: who signed it off, when, and the reconciliation they signed.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **signed_off_by** | **str** | Optional | The identifier of the user who signed the take-on off. |
| **signed_off_at** | **datetime** | Optional | The datetime the take-on was signed off. |
| **take_on_date** | **datetime** | Optional | The take-on date that was signed off. While the sign-off is in force, no set holdings, adjust holdings or cancellation of either dated on or before it is accepted on a locked portfolio. |
| **reconciliation_as_at** | **datetime** | Optional | The asAt of the reconciliation that was signed off. |
| **summary** | [TaxTakeOnCheckSummary](TaxTakeOnCheckSummary.md) | Optional | *No description available.* |
| **locked_funds** | [List[ResourceId]](ResourceId.md) | Optional | The scope and code of each fund whose portfolios the sign-off locks: the fund itself and, for a company, each member fund within its return. Every portfolio of each fund is locked, the fund&#39;s own portfolios as well as those its tax figures are read from. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxTakeOnSignOffDetails import TaxTakeOnSignOffDetails

instance = TaxTakeOnSignOffDetails(
    signed_off_by="...",  # optional — The identifier of the user who signed the take-on off.
    signed_off_at=datetime.now(),  # optional — The datetime the take-on was signed off.
    take_on_date=datetime.now(),  # optional — The take-on date that was signed off. While the sign-off is in force, no set holdings, adjust holdings or cancellation of either dated on or before it is accepted on a locked portfolio.
    reconciliation_as_at=datetime.now(),  # optional — The asAt of the reconciliation that was signed off.
    summary=TaxTakeOnCheckSummary(...),  # optional
    locked_funds=[]  # optional — The scope and code of each fund whose portfolios the sign-off locks: the fund itself and, for a company, each member fund within its return. Every portfolio of each fund is locked, the fund&#39;s own portfolios as well as those its tax figures are read from.
)
```

- [TaxTakeOnCheckSummary](TaxTakeOnCheckSummary.md)
- [ResourceId](ResourceId.md) — used in `locked_funds`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


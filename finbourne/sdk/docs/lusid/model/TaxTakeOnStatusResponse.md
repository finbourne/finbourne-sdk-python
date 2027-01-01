# TaxTakeOnStatusResponse

How far the chargeable gains take-on of a Fund or company has got, with the sign-off in force and the history of sign-offs and reopenings.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **state** | **str** | Optional | How far the take-on has got: NotStarted when no take-on record is loaded on or before the take-on date, Loaded when records are loaded and a check fails, Reconciled when no check fails and at least one passes, SignedOff when it has been signed off and not reopened. Available values: NotStarted, Loaded, Reconciled, SignedOff. |
| **take_on_date** | **datetime** | Optional | The take-on date the status is for: the date that was signed off when the take-on is signed off, otherwise the effectiveAt of the request. |
| **as_at** | **datetime** | Optional | The asAt the status was read at. |
| **is_company** | **bool** | Optional | True when the Fund is a company, so the checks cover each of its member funds within the return. |
| **summary** | [TaxTakeOnCheckSummary](TaxTakeOnCheckSummary.md) | Optional | *No description available.* |
| **sign_off** | [TaxTakeOnSignOffDetails](TaxTakeOnSignOffDetails.md) | Optional | *No description available.* |
| **history** | [List[TaxTakeOnHistoryEntry]](TaxTakeOnHistoryEntry.md) | Optional | Every sign-off and reopening of the take-on, oldest first, followed by a LockWithoutSignOff entry when portfolios are locked while no sign-off is in force. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxTakeOnStatusResponse import TaxTakeOnStatusResponse

instance = TaxTakeOnStatusResponse(
    fund_id=ResourceId(...),  # optional
    state="...",  # optional — How far the take-on has got: NotStarted when no take-on record is loaded on or before the take-on date, Loaded when records are loaded and a check fails, Reconciled when no check fails and at least one passes, SignedOff when it has been signed off and not reopened. Available values: NotStarted, Loaded, Reconciled, SignedOff.
    take_on_date=datetime.now(),  # optional — The take-on date the status is for: the date that was signed off when the take-on is signed off, otherwise the effectiveAt of the request.
    as_at=datetime.now(),  # optional — The asAt the status was read at.
    is_company=True,  # optional — True when the Fund is a company, so the checks cover each of its member funds within the return.
    summary=TaxTakeOnCheckSummary(...),  # optional
    sign_off=TaxTakeOnSignOffDetails(...),  # optional
    history=[]  # optional — Every sign-off and reopening of the take-on, oldest first, followed by a LockWithoutSignOff entry when portfolios are locked while no sign-off is in force.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [TaxTakeOnCheckSummary](TaxTakeOnCheckSummary.md)
- [TaxTakeOnSignOffDetails](TaxTakeOnSignOffDetails.md)
- [TaxTakeOnHistoryEntry](TaxTakeOnHistoryEntry.md) — used in `history`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# TaxTakeOnHistoryEntry

One entry in the history of a chargeable gains take-on: a sign-off, a reopening, or a sign-off withdrawn as it was made.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **action** | **str** | Optional | SignOff, Reopen, Void for a sign-off that was withdrawn as it was made because the take-on records changed underneath it, or LockWithoutSignOff. A LockWithoutSignOff entry is always the last one and is not a recorded step: it reports that portfolios are locked while no sign-off is in force, as a sign-off or a reopening that failed part way leaves them. Sign the take-on off again to complete it, or reopen it to release them. |
| **by** | **str** | Optional | The identifier of the user who took the action. Absent on a LockWithoutSignOff entry. |
| **at** | **datetime** | Optional | The datetime the action was taken. On a LockWithoutSignOff entry, the asAt the status was read at. |
| **take_on_date** | **datetime** | Optional | The take-on date the action applied to. On a LockWithoutSignOff entry, the date the portfolios are locked up to. |
| **reconciliation_as_at** | **datetime** | Optional | The asAt of the reconciliation that was signed off. Absent on a reopening. |
| **reason** | **str** | Optional | The reason given for a reopening. On a LockWithoutSignOff entry, the portfolios that are locked and what to do. Absent on a sign-off. |
| **summary** | [TaxTakeOnCheckSummary](TaxTakeOnCheckSummary.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxTakeOnHistoryEntry import TaxTakeOnHistoryEntry

instance = TaxTakeOnHistoryEntry(
    action="...",  # optional — SignOff, Reopen, Void for a sign-off that was withdrawn as it was made because the take-on records changed underneath it, or LockWithoutSignOff. A LockWithoutSignOff entry is always the last one and is not a recorded step: it reports that portfolios are locked while no sign-off is in force, as a sign-off or a reopening that failed part way leaves them. Sign the take-on off again to complete it, or reopen it to release them.
    by="...",  # optional — The identifier of the user who took the action. Absent on a LockWithoutSignOff entry.
    at=datetime.now(),  # optional — The datetime the action was taken. On a LockWithoutSignOff entry, the asAt the status was read at.
    take_on_date=datetime.now(),  # optional — The take-on date the action applied to. On a LockWithoutSignOff entry, the date the portfolios are locked up to.
    reconciliation_as_at=datetime.now(),  # optional — The asAt of the reconciliation that was signed off. Absent on a reopening.
    reason="...",  # optional — The reason given for a reopening. On a LockWithoutSignOff entry, the portfolios that are locked and what to do. Absent on a sign-off.
    summary=TaxTakeOnCheckSummary(...)  # optional
)
```

- [TaxTakeOnCheckSummary](TaxTakeOnCheckSummary.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


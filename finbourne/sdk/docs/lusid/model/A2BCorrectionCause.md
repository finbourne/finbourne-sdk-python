# A2BCorrectionCause

A transaction behind a BackdatedCorrection movement, with the journal action that put it there
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **transaction_id** | **str** | Optional | The unique identifier of the transaction behind the correction. |
| **action** | **str** | Optional | How the late change reached the ledger: TrueUp for a transaction that was booked, Reversal for one that was cancelled, ReversalAndTrueUp for one that was amended. Available values: TrueUp, Reversal, ReversalAndTrueUp. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.A2BCorrectionCause import A2BCorrectionCause

instance = A2BCorrectionCause(
    transaction_id="...",  # optional — The unique identifier of the transaction behind the correction.
    action="..."  # optional — How the late change reached the ledger: TrueUp for a transaction that was booked, Reversal for one that was cancelled, ReversalAndTrueUp for one that was amended. Available values: TrueUp, Reversal, ReversalAndTrueUp.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


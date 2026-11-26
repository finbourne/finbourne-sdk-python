# ReplayTransactionOutcome

What a DryRun preview found for one requested item. `Outcome` is Sent, Skipped or Failed, and `Reason` is set for Skipped and Failed.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_scope** | **str** | Required | *No description available.* |
| **portfolio_code** | **str** | Required | *No description available.* |
| **transaction_id** | **str** | Required | *No description available.* |
| **outcome** | **str** | Required | *No description available.* |
| **reason** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.ReplayTransactionOutcome import ReplayTransactionOutcome

instance = ReplayTransactionOutcome(
    portfolio_scope="...",  # required
    portfolio_code="...",  # required
    transaction_id="...",  # required
    outcome="...",  # required
    reason="..."  # optional
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


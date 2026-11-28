# ReplayTransactionsRequest

Request to replay one or more transactions through a TPF instance. The instance ID is specified in the route path.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **transactions** | [List[ReplayTransactionItem]](ReplayTransactionItem.md) | Required | The transactions to replay, each named by its portfolio. |
| **mode** | **str** | Required | Replay mode - DryRun (preview only) or Committed (real send). A DryRun previews at most 50 transactions. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.ReplayTransactionsRequest import ReplayTransactionsRequest

instance = ReplayTransactionsRequest(
    transactions=[],  # required — The transactions to replay, each named by its portfolio.
    mode="..."  # required — Replay mode - DryRun (preview only) or Committed (real send). A DryRun previews at most 50 transactions.
)
```


## Related Models

- [ReplayTransactionItem](ReplayTransactionItem.md) — used in `transactions`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


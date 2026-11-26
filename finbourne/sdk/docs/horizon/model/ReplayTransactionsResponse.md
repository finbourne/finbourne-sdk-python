# ReplayTransactionsResponse

Response from a replay transactions operation. For DryRun, `PayloadOutput` carries the preview payload in the instance's configured output format (CSV or XML) and `Outcomes` holds one entry per requested item; for Committed both are empty.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **batch_reference_id** | **str** | Required | *No description available.* |
| **mode** | **str** | Required | *No description available.* |
| **transaction_count** | **int** | Required | *No description available.* |
| **payload_output** | **str** | Required | *No description available.* |
| **message** | **str** | Required | *No description available.* |
| **outcomes** | [List[ReplayTransactionOutcome]](ReplayTransactionOutcome.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.ReplayTransactionsResponse import ReplayTransactionsResponse

instance = ReplayTransactionsResponse(
    batch_reference_id="...",  # required
    mode="...",  # required
    transaction_count=0,  # required
    payload_output="...",  # required
    message="...",  # required
    outcomes=[]  # optional
)
```

- [ReplayTransactionOutcome](ReplayTransactionOutcome.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


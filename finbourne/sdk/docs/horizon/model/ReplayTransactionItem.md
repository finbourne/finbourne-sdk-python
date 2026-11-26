# ReplayTransactionItem

One transaction to replay, named by the portfolio it belongs to.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_scope** | **str** | Required | Scope of the portfolio the transaction belongs to. |
| **portfolio_code** | **str** | Required | Code of the portfolio the transaction belongs to. |
| **transaction_id** | **str** | Required | The LUSID transaction ID. |
| **send_as_new** | **bool** | Optional | Publish the transaction as New even when it is identical to the last row sent. Omitted means false. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.ReplayTransactionItem import ReplayTransactionItem

instance = ReplayTransactionItem(
    portfolio_scope="...",  # required — Scope of the portfolio the transaction belongs to.
    portfolio_code="...",  # required — Code of the portfolio the transaction belongs to.
    transaction_id="...",  # required — The LUSID transaction ID.
    send_as_new=True  # optional — Publish the transaction as New even when it is identical to the last row sent. Omitted means false.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


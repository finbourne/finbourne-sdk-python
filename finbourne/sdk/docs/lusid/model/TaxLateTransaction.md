# TaxLateTransaction

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **transaction_id** | **str** | Required | The identifier of the transaction. |
| **change_type** | **str** | Required | What was done to the transaction. Available values: TransactionAdded, TransactionAmended, TransactionCancelled. |
| **instrument_id** | **str** | Required | The LUSID unique identifier of the transaction&#39;s instrument. |
| **instrument_name** | **str** | Optional | The name of the transaction&#39;s instrument. |
| **transaction_type** | **str** | Required | The type of the transaction. |
| **trade_date** | **datetime** | Required | The trade date of the transaction. |
| **settlement_date** | **datetime** | Required | The settlement date of the transaction. |
| **entered_at** | **datetime** | Optional | The asAt the change was made at. Absent where the records do not carry it. |
| **user_id** | **str** | Optional | The user who made the change. Absent where the records do not carry it. |
| **in_period** | **bool** | Required | Whether the trade date is inside the tax period. A transaction dated before the period is listed as well, because it changes what the period opens with. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxLateTransaction import TaxLateTransaction

instance = TaxLateTransaction(
    portfolio=ResourceId(...),  # required
    transaction_id="...",  # required — The identifier of the transaction.
    change_type="...",  # required — What was done to the transaction. Available values: TransactionAdded, TransactionAmended, TransactionCancelled.
    instrument_id="...",  # required — The LUSID unique identifier of the transaction&#39;s instrument.
    instrument_name="...",  # optional — The name of the transaction&#39;s instrument.
    transaction_type="...",  # required — The type of the transaction.
    trade_date=datetime.now(),  # required — The trade date of the transaction.
    settlement_date=datetime.now(),  # required — The settlement date of the transaction.
    entered_at=datetime.now(),  # optional — The asAt the change was made at. Absent where the records do not carry it.
    user_id="...",  # optional — The user who made the change. Absent where the records do not carry it.
    in_period=True  # required — Whether the trade date is inside the tax period. A transaction dated before the period is listed as well, because it changes what the period opens with.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


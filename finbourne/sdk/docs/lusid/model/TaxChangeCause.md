# TaxChangeCause

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **type** | **str** | Required | The kind of change. Available values: TransactionAdded, TransactionAmended, TransactionCancelled, InstrumentEvent, Price, Classification, Override, ConfigurationVersion, Acknowledgement. Price and ConfigurationVersion are never produced, and further values may be added. |
| **id** | **str** | Required | The identifier of the change: the transaction id for a transaction cause, the instrument event id for an InstrumentEvent, instrument:property for a Classification or an Override, and the row&#39;s itemId for an Acknowledgement. |
| **description** | **str** | Required | A description of the change. The reason given, for an Acknowledgement. |
| **portfolio** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **user_id** | **str** | Optional | The user who made the change. Absent where the records do not carry it. |
| **as_at** | **datetime** | Optional | The asAt the change was made at. Absent where the records do not carry it. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxChangeCause import TaxChangeCause

instance = TaxChangeCause(
    type="...",  # required — The kind of change. Available values: TransactionAdded, TransactionAmended, TransactionCancelled, InstrumentEvent, Price, Classification, Override, ConfigurationVersion, Acknowledgement. Price and ConfigurationVersion are never produced, and further values may be added.
    id="...",  # required — The identifier of the change: the transaction id for a transaction cause, the instrument event id for an InstrumentEvent, instrument:property for a Classification or an Override, and the row&#39;s itemId for an Acknowledgement.
    description="...",  # required — A description of the change. The reason given, for an Acknowledgement.
    portfolio=ResourceId(...),  # optional
    user_id="...",  # optional — The user who made the change. Absent where the records do not carry it.
    as_at=datetime.now()  # optional — The asAt the change was made at. Absent where the records do not carry it.
)
```

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


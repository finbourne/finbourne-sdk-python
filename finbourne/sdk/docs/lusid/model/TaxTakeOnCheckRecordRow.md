# TaxTakeOnCheckRecordRow

One record behind a side of a take-on reconciliation check.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **side** | **str** | Optional | Expected for a record of the take-on as loaded, Actual for a LUSID record. |
| **record_type** | **str** | Optional | The kind of record: LoadedTaxLot, LoadedAddition, Transaction, TaxLot, Addition or Holding. |
| **record_id** | **str** | Optional | The identifier of the record: a loaded lot or addition, a transaction id or a tax lot id. |
| **fund_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **instrument_id** | **str** | Optional | The LUSID unique identifier of the instrument. Absent on a fund-level row. |
| **pool_role** | **str** | Optional | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. |
| **var_date** | **datetime** | Optional | The date of the record: the purchase date of a lot, the date of an addition or the date of a transaction. |
| **units** | **float** | Optional | The units of the record, where it carries units. |
| **amount** | **float** | Optional | The amount of the record in the figure the check compares, where it carries one. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxTakeOnCheckRecordRow import TaxTakeOnCheckRecordRow

instance = TaxTakeOnCheckRecordRow(
    side="...",  # optional — Expected for a record of the take-on as loaded, Actual for a LUSID record.
    record_type="...",  # optional — The kind of record: LoadedTaxLot, LoadedAddition, Transaction, TaxLot, Addition or Holding.
    record_id="...",  # optional — The identifier of the record: a loaded lot or addition, a transaction id or a tax lot id.
    fund_id=ResourceId(...),  # optional
    portfolio_id=ResourceId(...),  # optional
    instrument_id="...",  # optional — The LUSID unique identifier of the instrument. Absent on a fund-level row.
    pool_role="...",  # optional — The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row.
    var_date=datetime.now(),  # optional — The date of the record: the purchase date of a lot, the date of an addition or the date of a transaction.
    units=0.0,  # optional — The units of the record, where it carries units.
    amount=0.0  # optional — The amount of the record in the figure the check compares, where it carries one.
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


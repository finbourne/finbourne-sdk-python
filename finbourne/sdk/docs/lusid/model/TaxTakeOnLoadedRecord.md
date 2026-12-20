# TaxTakeOnLoadedRecord

One record of a chargeable gains take-on as it was loaded: a tax lot, or an addition to a 1982 holding.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **record_id** | **str** | Optional | The identifier of the loaded record, unique within a response. |
| **record_type** | **str** | Optional | LoadedTaxLot for a tax lot of the take-on, LoadedAddition for an addition to a 1982 holding. |
| **fund_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **instrument_id** | **str** | Optional | The LUSID unique identifier of the instrument. Absent on a fund-level row. |
| **pool_role** | **str** | Optional | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. |
| **loaded_effective_at** | **datetime** | Optional | The effective datetime the record was loaded at. |
| **loaded_as_at** | **datetime** | Optional | The asAt the record was loaded at. |
| **var_date** | **datetime** | Optional | The purchase date of a loaded lot, or the date of an addition. |
| **units** | **float** | Optional | The units of a loaded lot. Absent on an addition. |
| **cost** | **float** | Optional | The cost of a loaded lot in the portfolio&#39;s base currency, or the cost of an addition. |
| **indexation** | **float** | Optional | The indexation allowance loaded with the record. Absent when none was loaded. |
| **indexed_to** | **datetime** | Optional | The date the loaded indexation runs to. Absent when none was loaded. |
| **original_cost** | **float** | Optional | The original cost of a 1982 or 1965 holding. Absent when none was loaded. |
| **market_value1982** | **float** | Optional | The 31 March 1982 market value of a 1982 or 1965 holding. Absent when none was loaded. |
| **rebasing_election** | **bool** | Optional | Whether a rebasing election was loaded with the record. Absent when none was loaded. |
| **paid_cost** | **float** | Optional | The cost paid for an addition, where it differs from its cost. Absent when none was loaded. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxTakeOnLoadedRecord import TaxTakeOnLoadedRecord

instance = TaxTakeOnLoadedRecord(
    record_id="...",  # optional — The identifier of the loaded record, unique within a response.
    record_type="...",  # optional — LoadedTaxLot for a tax lot of the take-on, LoadedAddition for an addition to a 1982 holding.
    fund_id=ResourceId(...),  # optional
    portfolio_id=ResourceId(...),  # optional
    instrument_id="...",  # optional — The LUSID unique identifier of the instrument. Absent on a fund-level row.
    pool_role="...",  # optional — The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row.
    loaded_effective_at=datetime.now(),  # optional — The effective datetime the record was loaded at.
    loaded_as_at=datetime.now(),  # optional — The asAt the record was loaded at.
    var_date=datetime.now(),  # optional — The purchase date of a loaded lot, or the date of an addition.
    units=0.0,  # optional — The units of a loaded lot. Absent on an addition.
    cost=0.0,  # optional — The cost of a loaded lot in the portfolio&#39;s base currency, or the cost of an addition.
    indexation=0.0,  # optional — The indexation allowance loaded with the record. Absent when none was loaded.
    indexed_to=datetime.now(),  # optional — The date the loaded indexation runs to. Absent when none was loaded.
    original_cost=0.0,  # optional — The original cost of a 1982 or 1965 holding. Absent when none was loaded.
    market_value1982=0.0,  # optional — The 31 March 1982 market value of a 1982 or 1965 holding. Absent when none was loaded.
    rebasing_election=True,  # optional — Whether a rebasing election was loaded with the record. Absent when none was loaded.
    paid_cost=0.0  # optional — The cost paid for an addition, where it differs from its cost. Absent when none was loaded.
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


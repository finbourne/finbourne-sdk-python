# TaxTakeOnCheckResponse

One check of a take-on reconciliation with the records behind each of its sides.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **check_id** | **str** | Optional | The identifier of the check, stable across reads of the same take-on. Pass it to GetTaxTakeOnReconciliationCheck to see the records behind the row. |
| **check_code** | **str** | Optional | The kind of check: HoldingPosition, NominalRollForward, PoolUnits, PoolRecordUnits, PoolRecordCost, PoolRecordIndexedCost, PoolRecordIndexedTo, Holding1982OriginalCost, Holding1982MarketValue, AdditionCost or AdditionIndexation. BroughtForwardVintage, BroughtForwardLosses and LoanRelationshipCarryingValue are reserved for checks against the prior return and are not produced yet. |
| **level** | **str** | Optional | What the row compares: Holding, Pool, PoolRecord or Addition. Fund is reserved for a figure of the fund as a whole and is not produced yet. |
| **fund_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **instrument_id** | **str** | Optional | The LUSID unique identifier of the instrument. Absent on a fund-level row. |
| **pool_role** | **str** | Optional | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. |
| **record_id** | **str** | Optional | The identifier of the record within the holding, for example the date of a 1982 holding addition. Absent when the row covers the whole holding or pool record. |
| **compared_at** | **datetime** | Optional | The effective datetime the two sides are compared at: the datetime the take-on was loaded at, or the take-on date for a check that rolls the loaded position forward. |
| **expected** | **float** | Optional | The figure from the take-on as loaded. A cost or an indexed cost is the sum of the loaded lots with each lot rounded to the base currency of its portfolio as the take-on booked it. Absent on a check that compares dates. |
| **actual** | **float** | Optional | The figure LUSID holds. Absent on a check that compares dates. |
| **difference** | **float** | Optional | Actual less expected. Absent on a check that compares dates. |
| **tolerance** | **float** | Optional | The largest absolute difference that still passes: zero for units, 0.005 for amounts so that they agree to the penny. |
| **expected_date** | **datetime** | Optional | The date from the take-on as loaded, on a check that compares dates. |
| **actual_date** | **datetime** | Optional | The date LUSID holds, on a check that compares dates. |
| **status** | **str** | Optional | Pass, Fail or NotApplicable. |
| **message** | **str** | Optional | A description of what was compared and, on a failing check, of the break. |
| **expected_records** | [List[TaxTakeOnCheckRecordRow]](TaxTakeOnCheckRecordRow.md) | Optional | The records of the take-on as loaded that make up the expected figure. |
| **actual_records** | [List[TaxTakeOnCheckRecordRow]](TaxTakeOnCheckRecordRow.md) | Optional | The LUSID records that make up the actual figure. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxTakeOnCheckResponse import TaxTakeOnCheckResponse

instance = TaxTakeOnCheckResponse(
    check_id="...",  # optional — The identifier of the check, stable across reads of the same take-on. Pass it to GetTaxTakeOnReconciliationCheck to see the records behind the row.
    check_code="...",  # optional — The kind of check: HoldingPosition, NominalRollForward, PoolUnits, PoolRecordUnits, PoolRecordCost, PoolRecordIndexedCost, PoolRecordIndexedTo, Holding1982OriginalCost, Holding1982MarketValue, AdditionCost or AdditionIndexation. BroughtForwardVintage, BroughtForwardLosses and LoanRelationshipCarryingValue are reserved for checks against the prior return and are not produced yet.
    level="...",  # optional — What the row compares: Holding, Pool, PoolRecord or Addition. Fund is reserved for a figure of the fund as a whole and is not produced yet.
    fund_id=ResourceId(...),  # optional
    portfolio_id=ResourceId(...),  # optional
    instrument_id="...",  # optional — The LUSID unique identifier of the instrument. Absent on a fund-level row.
    pool_role="...",  # optional — The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row.
    record_id="...",  # optional — The identifier of the record within the holding, for example the date of a 1982 holding addition. Absent when the row covers the whole holding or pool record.
    compared_at=datetime.now(),  # optional — The effective datetime the two sides are compared at: the datetime the take-on was loaded at, or the take-on date for a check that rolls the loaded position forward.
    expected=0.0,  # optional — The figure from the take-on as loaded. A cost or an indexed cost is the sum of the loaded lots with each lot rounded to the base currency of its portfolio as the take-on booked it. Absent on a check that compares dates.
    actual=0.0,  # optional — The figure LUSID holds. Absent on a check that compares dates.
    difference=0.0,  # optional — Actual less expected. Absent on a check that compares dates.
    tolerance=0.0,  # optional — The largest absolute difference that still passes: zero for units, 0.005 for amounts so that they agree to the penny.
    expected_date=datetime.now(),  # optional — The date from the take-on as loaded, on a check that compares dates.
    actual_date=datetime.now(),  # optional — The date LUSID holds, on a check that compares dates.
    status="...",  # optional — Pass, Fail or NotApplicable.
    message="...",  # optional — A description of what was compared and, on a failing check, of the break.
    expected_records=[],  # optional — The records of the take-on as loaded that make up the expected figure.
    actual_records=[]  # optional — The LUSID records that make up the actual figure.
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [TaxTakeOnCheckRecordRow](TaxTakeOnCheckRecordRow.md) — used in `expected_records`
- [TaxTakeOnCheckRecordRow](TaxTakeOnCheckRecordRow.md) — used in `actual_records`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


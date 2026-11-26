# FacilityPayableLine

A principal line on the facility payable in a Fund's journal.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **var_date** | **datetime** | Required | The line&#39;s activity date. |
| **principal** | **float** | Required | The principal the line puts on the payable: positive for a draw, negative for a repayment. |
| **currency** | **str** | Required | The currency of the line. |
| **general_ledger_account_code** | **str** | Optional | The general ledger account the Fund&#39;s posting rules mapped the line to. Absent when no rule mapped it. |
| **transaction_id** | **str** | Required | The transaction that booked the line. |
| **facility_id** | **str** | Optional | The Facility the transaction names. Absent when it names none. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FacilityPayableLine import FacilityPayableLine

instance = FacilityPayableLine(
    var_date=datetime.now(),  # required — The line&#39;s activity date.
    principal=0.0,  # required — The principal the line puts on the payable: positive for a draw, negative for a repayment.
    currency="...",  # required — The currency of the line.
    general_ledger_account_code="...",  # optional — The general ledger account the Fund&#39;s posting rules mapped the line to. Absent when no rule mapped it.
    transaction_id="...",  # required — The transaction that booked the line.
    facility_id="..."  # optional — The Facility the transaction names. Absent when it names none.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


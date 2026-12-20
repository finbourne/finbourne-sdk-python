# TaxLateChangeCorrectionLine

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **transaction_id** | **str** | Required | The identifier of the transaction, or other source, the lines were posted for. |
| **journal_entry_action** | **str** | Required | Whether the lines reverse what the ledger held or post it again. Available values: Reversal, TrueUp. |
| **accounting_date** | **datetime** | Required | The earliest date the lines are accounted for on. |
| **activity_date** | **datetime** | Required | The earliest date of the activity the lines correct. |
| **instrument_id** | **str** | Optional | The LUSID unique identifier of the lines&#39; instrument: the security&#39;s, where the lines are on a security and on the cash it settles in. |
| **economic_bucket** | **str** | Required | The economic bucket of the lines. |
| **base_amount** | **float** | Required | The sum of the lines in the base currency of the Fund, signed as the ledger signs them: a debit is positive. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxLateChangeCorrectionLine import TaxLateChangeCorrectionLine

instance = TaxLateChangeCorrectionLine(
    transaction_id="...",  # required — The identifier of the transaction, or other source, the lines were posted for.
    journal_entry_action="...",  # required — Whether the lines reverse what the ledger held or post it again. Available values: Reversal, TrueUp.
    accounting_date=datetime.now(),  # required — The earliest date the lines are accounted for on.
    activity_date=datetime.now(),  # required — The earliest date of the activity the lines correct.
    instrument_id="...",  # optional — The LUSID unique identifier of the lines&#39; instrument: the security&#39;s, where the lines are on a security and on the cash it settles in.
    economic_bucket="...",  # required — The economic bucket of the lines.
    base_amount=0.0  # required — The sum of the lines in the base currency of the Fund, signed as the ledger signs them: a debit is positive.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


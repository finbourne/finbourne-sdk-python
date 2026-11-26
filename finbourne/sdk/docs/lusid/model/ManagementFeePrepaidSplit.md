# ManagementFeePrepaidSplit

One partner line's prepaid management fee period, as a re-split found it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **prepaid_run_id** | **str** | Required | The fee run that prepaid the period. |
| **investor_record_id** | **str** | Required | The investor record the fee belongs to. |
| **commitment_line_id** | **str** | Required | The partner&#39;s register line. |
| **period_start** | **datetime** | Required | The start of the prepaid period, exclusive. |
| **period_end** | **datetime** | Required | The end of the prepaid period, inclusive. |
| **was_stale** | **bool** | Required | Whether the split the fund&#39;s books held between the fee payable and the receivable from the manager was out of date: deriving it again from the prepayment, the accruals and the payments to the manager changed it. |
| **is_current** | **bool** | Required | Whether the split the fund&#39;s books now hold is the one derived from the period&#39;s prepayment, accruals and payments to the manager. False only on a dry run over an out of date split. |
| **payment_transaction_ids** | **List[str]** | Required | The payments to the manager in the period booked or amended since its split was last derived. A cancelled payment cannot be named. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ManagementFeePrepaidSplit import ManagementFeePrepaidSplit

instance = ManagementFeePrepaidSplit(
    prepaid_run_id="...",  # required — The fee run that prepaid the period.
    investor_record_id="...",  # required — The investor record the fee belongs to.
    commitment_line_id="...",  # required — The partner&#39;s register line.
    period_start=datetime.now(),  # required — The start of the prepaid period, exclusive.
    period_end=datetime.now(),  # required — The end of the prepaid period, inclusive.
    was_stale=True,  # required — Whether the split the fund&#39;s books held between the fee payable and the receivable from the manager was out of date: deriving it again from the prepayment, the accruals and the payments to the manager changed it.
    is_current=True,  # required — Whether the split the fund&#39;s books now hold is the one derived from the period&#39;s prepayment, accruals and payments to the manager. False only on a dry run over an out of date split.
    payment_transaction_ids=  # required — The payments to the manager in the period booked or amended since its split was last derived. A cancelled payment cannot be named.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# ManagementFeeRequest

The request to calculate a period's management fee for the partners of a partnership fund.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **period_start** | **datetime** | Required | The start of the fee period, exclusive. |
| **period_end** | **datetime** | Required | The end of the fee period, inclusive. |
| **basis** | **str** | Optional | The capital base the fee is charged on. Available values: Auto, CommittedCapital, InvestedCapital. Auto charges on committed capital until the investment period ends and on invested capital after. |
| **offsets** | [List[ManagementFeeOffset]](ManagementFeeOffset.md) | Optional | Fee income received by the manager that offsets the management fee. A run with an offset is refused when the partners bearing a fee in the period are charged in more than one currency. |
| **book** | **bool** | Optional | When true, the net fee per partner is booked. |
| **prepaid** | **bool** | Optional | When true with book, the period&#39;s fee is booked in advance: the fund prepays each partner&#39;s gross fee per component against the fee payable at the period&#39;s start, and the partnership ledger is not charged. Offsets are not prepaid. Fee runs accruing inside the period then charge the fee against the prepayment, up to its balance and at the prepayment&#39;s rate, and any excess against the payable; an offset arising inside the period reduces the payable, and any part of it above the payable is booked as a receivable from the manager. Defaults to false. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ManagementFeeRequest import ManagementFeeRequest

instance = ManagementFeeRequest(
    period_start=datetime.now(),  # required — The start of the fee period, exclusive.
    period_end=datetime.now(),  # required — The end of the fee period, inclusive.
    basis="...",  # optional — The capital base the fee is charged on. Available values: Auto, CommittedCapital, InvestedCapital. Auto charges on committed capital until the investment period ends and on invested capital after.
    offsets=[],  # optional — Fee income received by the manager that offsets the management fee. A run with an offset is refused when the partners bearing a fee in the period are charged in more than one currency.
    book=True,  # optional — When true, the net fee per partner is booked.
    prepaid=True  # optional — When true with book, the period&#39;s fee is booked in advance: the fund prepays each partner&#39;s gross fee per component against the fee payable at the period&#39;s start, and the partnership ledger is not charged. Offsets are not prepaid. Fee runs accruing inside the period then charge the fee against the prepayment, up to its balance and at the prepayment&#39;s rate, and any excess against the payable; an offset arising inside the period reduces the payable, and any part of it above the payable is booked as a receivable from the manager. Defaults to false.
)
```

- [ManagementFeeOffset](ManagementFeeOffset.md) — used in `offsets`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


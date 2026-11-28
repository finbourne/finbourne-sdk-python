# ManagementFeeResult

The outcome of a management fee calculation.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **period_start** | **datetime** | Required | The start of the fee period, exclusive. |
| **period_end** | **datetime** | Required | The end of the fee period, inclusive. |
| **basis** | **str** | Required | The capital base the fee is charged on. Available values: Auto, CommittedCapital, InvestedCapital. Auto charges on committed capital until the investment period ends and on invested capital after. |
| **lines** | [List[ManagementFeeLine]](ManagementFeeLine.md) | Required | The fee per partner. |
| **totals** | [ManagementFeeTotals](ManagementFeeTotals.md) | Optional | *No description available.* |
| **booked_transaction_ids** | **List[str]** | Required | The identifiers of the transactions booked, if any. |
| **fund_transaction_ids** | **List[str]** | Optional | The identifiers of the fee transactions the run holds in the fund&#39;s own books, one per partner and fee component, when the run was booked. |
| **warnings** | **List[str]** | Optional | What booking the run noticed but did not refuse, each starting with its code, for example a payment to the manager on the fee payable in a currency other than the fee&#39;s, which settles none of the payable an offset is set against (FeePaymentCurrencyIgnored), or a prepaid period in the year to the run&#39;s period end whose split between the fee payable and the receivable from the manager is out of date, because a payment to the manager was booked, amended or cancelled since it was derived (FeePrepaidSplitStale): its balances are provisional until the period is re-split. Absent when there is nothing to warn of. |
| **totals_by_currency** | [List[ManagementFeeCurrencyTotals]](ManagementFeeCurrencyTotals.md) | Optional | The totals per currency the partners are charged the fee in, on every run, whether they are charged in one currency or several. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ManagementFeeResult import ManagementFeeResult

instance = ManagementFeeResult(
    fund_id=ResourceId(...),  # required
    period_start=datetime.now(),  # required — The start of the fee period, exclusive.
    period_end=datetime.now(),  # required — The end of the fee period, inclusive.
    basis="...",  # required — The capital base the fee is charged on. Available values: Auto, CommittedCapital, InvestedCapital. Auto charges on committed capital until the investment period ends and on invested capital after.
    lines=[],  # required — The fee per partner.
    totals=ManagementFeeTotals(...),  # optional
    booked_transaction_ids=,  # required — The identifiers of the transactions booked, if any.
    fund_transaction_ids=,  # optional — The identifiers of the fee transactions the run holds in the fund&#39;s own books, one per partner and fee component, when the run was booked.
    warnings=,  # optional — What booking the run noticed but did not refuse, each starting with its code, for example a payment to the manager on the fee payable in a currency other than the fee&#39;s, which settles none of the payable an offset is set against (FeePaymentCurrencyIgnored), or a prepaid period in the year to the run&#39;s period end whose split between the fee payable and the receivable from the manager is out of date, because a payment to the manager was booked, amended or cancelled since it was derived (FeePrepaidSplitStale): its balances are provisional until the period is re-split. Absent when there is nothing to warn of.
    totals_by_currency=[]  # optional — The totals per currency the partners are charged the fee in, on every run, whether they are charged in one currency or several.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ManagementFeeLine](ManagementFeeLine.md) — used in `lines`
- [ManagementFeeTotals](ManagementFeeTotals.md)
- [ManagementFeeCurrencyTotals](ManagementFeeCurrencyTotals.md) — used in `totals_by_currency`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# TaxLateChangeImpact

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **tax_period** | [TaxAccountingPeriod](TaxAccountingPeriod.md) | Required | *No description available.* |
| **return_status** | **str** | Required | The status of the period&#39;s tax return at asAt. A return has late changes only once it is Final. Available values: Draft, Prepared, Reviewed, SignedOff, Final. |
| **final_as_at** | **datetime** | Optional | The asAt the return went Final, which the tax records are compared from. Absent when the return is not Final, in which case nothing is compared. |
| **as_at** | **datetime** | Required | The asAt the tax records as they stand were read at. |
| **has_late_changes** | **bool** | Required | Whether any item of the tax records changed, or any transaction or instrument event that can reach them was written, since the return went Final. |
| **impact_digest** | **str** | Optional | Identifies the late changes found: two reads that find the same changed items and the same late transactions give the same digest, whatever asAt each was made at. Absent when the return is not Final. |
| **acknowledged** | **bool** | Required | Whether the late changes this digest identifies have been acknowledged: true when the latest acknowledgement recorded by asAt is of this digest. It goes back to false when the period&#39;s records change again. |
| **figures** | [List[TaxLateChangeFigure]](TaxLateChangeFigure.md) | Required | The headline figures of the return as it was finalised and as it stands. Empty when the return is not Final. |
| **changed_item_counts** | [List[TaxLateChangeItemCount]](TaxLateChangeItemCount.md) | Required | The number of changed items at each level of the tax records. Empty when the return is not Final. |
| **provisions_compared** | **bool** | Required | Whether the provisions are among the items compared. False where the provisions of more than 12 valuation points would have to be computed again, in which case the other levels are still compared. |
| **late_transactions** | [List[TaxLateTransaction]](TaxLateTransaction.md) | Required | The transactions of the Fund&#39;s own portfolios, dated on or before the end of the tax period, that were added, amended or cancelled since the return went Final, ordered by portfolio and transaction id. At most 500 are listed. |
| **late_transaction_count** | **int** | Required | The number of late transactions, however many are listed. |
| **instrument_events** | [List[TaxChangeCause]](TaxChangeCause.md) | Required | The instrument events on instruments the Fund holds or has traded that were created, amended or cancelled since the return went Final. |
| **corrections** | [TaxLateChangeCorrections](TaxLateChangeCorrections.md) | Required | *No description available.* |
| **acknowledgements** | [List[TaxLateChangeAcknowledgement]](TaxLateChangeAcknowledgement.md) | Required | The acknowledgements recorded against the return&#39;s late changes by asAt, oldest first. Each is of the late changes as they stood when it was made, which its impactDigest identifies. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxLateChangeImpact import TaxLateChangeImpact

instance = TaxLateChangeImpact(
    tax_period=TaxAccountingPeriod(...),  # required
    return_status="...",  # required — The status of the period&#39;s tax return at asAt. A return has late changes only once it is Final. Available values: Draft, Prepared, Reviewed, SignedOff, Final.
    final_as_at=datetime.now(),  # optional — The asAt the return went Final, which the tax records are compared from. Absent when the return is not Final, in which case nothing is compared.
    as_at=datetime.now(),  # required — The asAt the tax records as they stand were read at.
    has_late_changes=True,  # required — Whether any item of the tax records changed, or any transaction or instrument event that can reach them was written, since the return went Final.
    impact_digest="...",  # optional — Identifies the late changes found: two reads that find the same changed items and the same late transactions give the same digest, whatever asAt each was made at. Absent when the return is not Final.
    acknowledged=True,  # required — Whether the late changes this digest identifies have been acknowledged: true when the latest acknowledgement recorded by asAt is of this digest. It goes back to false when the period&#39;s records change again.
    figures=[],  # required — The headline figures of the return as it was finalised and as it stands. Empty when the return is not Final.
    changed_item_counts=[],  # required — The number of changed items at each level of the tax records. Empty when the return is not Final.
    provisions_compared=True,  # required — Whether the provisions are among the items compared. False where the provisions of more than 12 valuation points would have to be computed again, in which case the other levels are still compared.
    late_transactions=[],  # required — The transactions of the Fund&#39;s own portfolios, dated on or before the end of the tax period, that were added, amended or cancelled since the return went Final, ordered by portfolio and transaction id. At most 500 are listed.
    late_transaction_count=0,  # required — The number of late transactions, however many are listed.
    instrument_events=[],  # required — The instrument events on instruments the Fund holds or has traded that were created, amended or cancelled since the return went Final.
    corrections=TaxLateChangeCorrections(...),  # required
    acknowledgements=[]  # required — The acknowledgements recorded against the return&#39;s late changes by asAt, oldest first. Each is of the late changes as they stood when it was made, which its impactDigest identifies.
)
```


## Related Models

- [TaxAccountingPeriod](TaxAccountingPeriod.md)
- [TaxLateChangeFigure](TaxLateChangeFigure.md) — used in `figures`
- [TaxLateChangeItemCount](TaxLateChangeItemCount.md) — used in `changed_item_counts`
- [TaxLateTransaction](TaxLateTransaction.md) — used in `late_transactions`
- [TaxChangeCause](TaxChangeCause.md) — used in `instrument_events`
- [TaxLateChangeCorrections](TaxLateChangeCorrections.md)
- [TaxLateChangeAcknowledgement](TaxLateChangeAcknowledgement.md) — used in `acknowledgements`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


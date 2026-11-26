# ManagementFeeResplitResult

What a re-split of a partnership fund's prepaid management fee periods found and wrote.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **periods** | [List[ManagementFeePrepaidSplit]](ManagementFeePrepaidSplit.md) | Required | Every partner line&#39;s prepaid period the re-split read, in date order. |
| **written_transaction_ids** | **List[str]** | Required | The fee transactions the re-split wrote in the fund&#39;s own books, new or replaced. Empty on a dry run, and when no split changed. |
| **cancelled_transaction_ids** | **List[str]** | Required | The fee transactions the re-split cancelled in the fund&#39;s own books. Empty on a dry run, and when no split changed. |
| **warnings** | **List[str]** | Optional | What the re-split noticed but did not refuse, each starting with its code: on a dry run each out of date split (FeePrepaidSplitStale), and a payment to the manager in a currency other than the fee&#39;s (FeePaymentCurrencyIgnored). Absent when there is nothing to warn of. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ManagementFeeResplitResult import ManagementFeeResplitResult

instance = ManagementFeeResplitResult(
    fund_id=ResourceId(...),  # required
    periods=[],  # required — Every partner line&#39;s prepaid period the re-split read, in date order.
    written_transaction_ids=,  # required — The fee transactions the re-split wrote in the fund&#39;s own books, new or replaced. Empty on a dry run, and when no split changed.
    cancelled_transaction_ids=,  # required — The fee transactions the re-split cancelled in the fund&#39;s own books. Empty on a dry run, and when no split changed.
    warnings=  # optional — What the re-split noticed but did not refuse, each starting with its code: on a dry run each out of date split (FeePrepaidSplitStale), and a payment to the manager in a currency other than the fee&#39;s (FeePaymentCurrencyIgnored). Absent when there is nothing to warn of.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ManagementFeePrepaidSplit](ManagementFeePrepaidSplit.md) — used in `periods`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


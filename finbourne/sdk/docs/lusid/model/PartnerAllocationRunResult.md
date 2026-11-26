# PartnerAllocationRunResult

The outcome of a partner allocation run: the pools the period's income was split into and what, if anything,  could not be attributed to a pool.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **period_start** | **datetime** | Required | The start of the period to allocate, exclusive. |
| **period_end** | **datetime** | Required | The end of the period to allocate, inclusive. A valuation point must end on this date. |
| **nav_type_code** | **str** | Required | The NAV type to allocate under. Defaults to the fund&#39;s primary NAV type. |
| **status** | **str** | Required | The outcome of the run. Available values: Computed, Booked, DryRun. |
| **run_id** | **str** | Required | The identifier of the run, which prefixes every transaction it books. |
| **pools** | [List[PartnerAllocationPool]](PartnerAllocationPool.md) | Required | The pools of fund-level amount that were allocated, in the allocation bucket set&#39;s bucket order with any tag pools after. |
| **unattributed** | [List[UnattributedAmount]](UnattributedAmount.md) | Optional | Always empty: every profit and loss line is pooled or the run is refused. No longer required; removed once no published SDK requires it. |
| **booked_transaction_ids** | **List[str]** | Required | The identifiers of the transactions the run booked, if any. |
| **warnings** | **List[str]** | Optional | What the run noticed but did not refuse, for example an excluded investor record that is not on the register at the period end, or a fee accrual naming no investor that was pooled as unaccrued fee (AccruedFeeWithoutInvestor). |
| **ignored_tags** | [List[IgnoredDistributionTag]](IgnoredDistributionTag.md) | Optional | The distribution character tags the run did not pool by, by account. |
| **accrued_fees** | [List[AccruedFeeLine]](AccruedFeeLine.md) | Optional | The management fees accrued per partner in the period, which the accrual allocates and the run therefore leaves out of the pools. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerAllocationRunResult import PartnerAllocationRunResult

instance = PartnerAllocationRunResult(
    fund_id=ResourceId(...),  # required
    period_start=datetime.now(),  # required — The start of the period to allocate, exclusive.
    period_end=datetime.now(),  # required — The end of the period to allocate, inclusive. A valuation point must end on this date.
    nav_type_code="...",  # required — The NAV type to allocate under. Defaults to the fund&#39;s primary NAV type.
    status="...",  # required — The outcome of the run. Available values: Computed, Booked, DryRun.
    run_id="...",  # required — The identifier of the run, which prefixes every transaction it books.
    pools=[],  # required — The pools of fund-level amount that were allocated, in the allocation bucket set&#39;s bucket order with any tag pools after.
    unattributed=[],  # optional — Always empty: every profit and loss line is pooled or the run is refused. No longer required; removed once no published SDK requires it.
    booked_transaction_ids=,  # required — The identifiers of the transactions the run booked, if any.
    warnings=,  # optional — What the run noticed but did not refuse, for example an excluded investor record that is not on the register at the period end, or a fee accrual naming no investor that was pooled as unaccrued fee (AccruedFeeWithoutInvestor).
    ignored_tags=[],  # optional — The distribution character tags the run did not pool by, by account.
    accrued_fees=[]  # optional — The management fees accrued per partner in the period, which the accrual allocates and the run therefore leaves out of the pools.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [PartnerAllocationPool](PartnerAllocationPool.md) — used in `pools`
- [UnattributedAmount](UnattributedAmount.md) — used in `unattributed`
- [IgnoredDistributionTag](IgnoredDistributionTag.md) — used in `ignored_tags`
- [AccruedFeeLine](AccruedFeeLine.md) — used in `accrued_fees`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


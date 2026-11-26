# PartnerAllocationPool

One pool of an allocation run: an amount of a given character, split across the partners on a basis.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **character** | **str** | Required | The character of the pool&#39;s amount, for example Income, RealisedGain or Expense. |
| **origin_member_short_code** | **str** | Optional | For a deal-linked pool, the short code of the member fund the amount originates from. |
| **pool_amount** | **float** | Required | The amount in the pool. |
| **basis** | **str** | Required | The basis the pool was shared on. Available values: CommittedCapital, PaidInCapital, DealPaidIn. |
| **basis_source** | **str** | Optional | Where the figures a deal pool was shared on came from; absent on a fund-level pool, which is shared on the register&#39;s balances. Available values: DealContributions (what each partner paid into the pool&#39;s deal, from the booked allocation events), Fallback (a deal pool no partner has paid into, shared on its character&#39;s fund-level basis instead). |
| **allocations** | [List[PartnerAllocation]](PartnerAllocation.md) | Required | Each partner&#39;s share of the pool; a partner who took none is listed at 0.00 with the reason. |
| **residual** | **float** | Required | The rounding residual, carried by the largest allocation. |
| **pool_id** | **str** | Required | The pool&#39;s identifier: the allocation rule&#39;s bucket id, or TAG: followed by the character for lines pooled by their distribution character tag. |
| **bucket_set** | **str** | Required | The code of the allocation bucket set the pool was classified by, with its version, for example PA-ALLOCATION-v1. |
| **basis_level** | **str** | Required | Which level of the basis precedence decided the pool&#39;s basis. Available values: Rule (the bucket rule&#39;s own basis), CharacterDefault (the configuration&#39;s allocationBases entry for the character), BuiltIn (the built-in default for the character). |
| **exemption** | **str** | Required | The register flag that sat partners out of the pool. Available values: None, FeeExempt, ExpenseExempt. |
| **excluded_investor_record_ids** | **List[str]** | Optional | The partners the pool&#39;s rule left out of it. |
| **report_row** | **str** | Optional | The capital account row the pool&#39;s allocations land on, derived from the character. Available values: NetOperatingIncome, ManagementFeesGross, RealisedGainLoss, UnrealisedGainLoss. |
| **sources** | [PartnerAllocationPoolSources](PartnerAllocationPoolSources.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerAllocationPool import PartnerAllocationPool

instance = PartnerAllocationPool(
    character="...",  # required — The character of the pool&#39;s amount, for example Income, RealisedGain or Expense.
    origin_member_short_code="...",  # optional — For a deal-linked pool, the short code of the member fund the amount originates from.
    pool_amount=0.0,  # required — The amount in the pool.
    basis="...",  # required — The basis the pool was shared on. Available values: CommittedCapital, PaidInCapital, DealPaidIn.
    basis_source="...",  # optional — Where the figures a deal pool was shared on came from; absent on a fund-level pool, which is shared on the register&#39;s balances. Available values: DealContributions (what each partner paid into the pool&#39;s deal, from the booked allocation events), Fallback (a deal pool no partner has paid into, shared on its character&#39;s fund-level basis instead).
    allocations=[],  # required — Each partner&#39;s share of the pool; a partner who took none is listed at 0.00 with the reason.
    residual=0.0,  # required — The rounding residual, carried by the largest allocation.
    pool_id="...",  # required — The pool&#39;s identifier: the allocation rule&#39;s bucket id, or TAG: followed by the character for lines pooled by their distribution character tag.
    bucket_set="...",  # required — The code of the allocation bucket set the pool was classified by, with its version, for example PA-ALLOCATION-v1.
    basis_level="...",  # required — Which level of the basis precedence decided the pool&#39;s basis. Available values: Rule (the bucket rule&#39;s own basis), CharacterDefault (the configuration&#39;s allocationBases entry for the character), BuiltIn (the built-in default for the character).
    exemption="...",  # required — The register flag that sat partners out of the pool. Available values: None, FeeExempt, ExpenseExempt.
    excluded_investor_record_ids=,  # optional — The partners the pool&#39;s rule left out of it.
    report_row="...",  # optional — The capital account row the pool&#39;s allocations land on, derived from the character. Available values: NetOperatingIncome, ManagementFeesGross, RealisedGainLoss, UnrealisedGainLoss.
    sources=PartnerAllocationPoolSources(...)  # required
)
```

- [PartnerAllocation](PartnerAllocation.md) — used in `allocations`
- [PartnerAllocationPoolSources](PartnerAllocationPoolSources.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


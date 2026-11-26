# AllocationRule

The allocation character of one P&L or fees bucket of the allocation bucket set, and optionally how its pools  are shared, echoed as stored. The effective block, overridden fields and source are derived on the way out and  ignored on the way in, so a read written back pins nothing.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **bucket_id** | **str** | Required | The bucket of the allocation bucket set the rule applies to. |
| **character** | **str** | Optional | The allocation character of the bucket&#39;s lines, which decides the capital account row. Available values: Income, RealisedGain, UnrealisedGain, OtherIncome, ManagementFee, Expense. Fixed by the set, and so omitted, when the allocation bucket set is a system set. |
| **basis** | **str** | Optional | The register balance the bucket&#39;s pools are shared on. Available values: CommittedCapital, PaidInCapital. Omit to take the character&#39;s default from allocationBases or the built-in default; returned as stored, with what the fund uses under effective. A pool that names its origin member is shared on deal paid-in unless its rule names a basis, and a rule may not ask for deal paid-in. Available values: CommittedCapital, PaidInCapital. |
| **exemption** | **str** | Optional | Which register flag sits a partner out of the bucket&#39;s pools. Available values: None, FeeExempt, ExpenseExempt. Omit to take the character&#39;s default (FeeExempt for ManagementFee, ExpenseExempt for Expense, otherwise None); returned as stored, with what the fund uses under effective. Available values: None, FeeExempt, ExpenseExempt. |
| **excluded_investor_record_ids** | **List[str]** | Optional | Investor records that sit out every pool of the bucket. Optional. |
| **effective** | [AllocationRuleEffective](AllocationRuleEffective.md) | Optional | *No description available.* |
| **overridden_fields** | **List[str]** | Optional | On a system set&#39;s rule, the fields this configuration overrides; absent on a configuration&#39;s own rule. Read-only. |
| **source** | **str** | Optional | Where the rule&#39;s character comes from: System for a released system set, Configuration for the configuration&#39;s own set. Read-only. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationRule import AllocationRule

instance = AllocationRule(
    bucket_id="...",  # required — The bucket of the allocation bucket set the rule applies to.
    character="...",  # optional — The allocation character of the bucket&#39;s lines, which decides the capital account row. Available values: Income, RealisedGain, UnrealisedGain, OtherIncome, ManagementFee, Expense. Fixed by the set, and so omitted, when the allocation bucket set is a system set.
    basis="...",  # optional — The register balance the bucket&#39;s pools are shared on. Available values: CommittedCapital, PaidInCapital. Omit to take the character&#39;s default from allocationBases or the built-in default; returned as stored, with what the fund uses under effective. A pool that names its origin member is shared on deal paid-in unless its rule names a basis, and a rule may not ask for deal paid-in. Available values: CommittedCapital, PaidInCapital.
    exemption="...",  # optional — Which register flag sits a partner out of the bucket&#39;s pools. Available values: None, FeeExempt, ExpenseExempt. Omit to take the character&#39;s default (FeeExempt for ManagementFee, ExpenseExempt for Expense, otherwise None); returned as stored, with what the fund uses under effective. Available values: None, FeeExempt, ExpenseExempt.
    excluded_investor_record_ids=,  # optional — Investor records that sit out every pool of the bucket. Optional.
    effective=AllocationRuleEffective(...),  # optional
    overridden_fields=,  # optional — On a system set&#39;s rule, the fields this configuration overrides; absent on a configuration&#39;s own rule. Read-only.
    source="..."  # optional — Where the rule&#39;s character comes from: System for a released system set, Configuration for the configuration&#39;s own set. Read-only.
)
```

- [AllocationRuleEffective](AllocationRuleEffective.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


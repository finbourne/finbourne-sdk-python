# AllocationRuleEffective

What a rule's pools actually use once the defaults are applied. Read-only: derived on the way out and ignored on  the way in.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **basis** | **str** | Required | The basis the bucket&#39;s fund-level pools are shared on. Available values: CommittedCapital, PaidInCapital. |
| **exemption** | **str** | Required | The register flag that sits partners out of the bucket&#39;s pools. Available values: None, FeeExempt, ExpenseExempt. |
| **report_row** | **str** | Optional | The capital account row the bucket&#39;s allocations land on, derived from the character. Available values: NetOperatingIncome, ManagementFeesGross, RealisedGainLoss, UnrealisedGainLoss. |
| **basis_level** | **str** | Required | Which level of the basis precedence decided the basis. Available values: Rule, CharacterDefault, BuiltIn. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationRuleEffective import AllocationRuleEffective

instance = AllocationRuleEffective(
    basis="...",  # required — The basis the bucket&#39;s fund-level pools are shared on. Available values: CommittedCapital, PaidInCapital.
    exemption="...",  # required — The register flag that sits partners out of the bucket&#39;s pools. Available values: None, FeeExempt, ExpenseExempt.
    report_row="...",  # optional — The capital account row the bucket&#39;s allocations land on, derived from the character. Available values: NetOperatingIncome, ManagementFeesGross, RealisedGainLoss, UnrealisedGainLoss.
    basis_level="..."  # required — Which level of the basis precedence decided the basis. Available values: Rule, CharacterDefault, BuiltIn.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


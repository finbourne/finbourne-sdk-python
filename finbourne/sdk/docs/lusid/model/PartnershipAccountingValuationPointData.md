# PartnershipAccountingValuationPointData

The partnership accounting view of a valuation point: what is left on the income summary to allocate to the  partners, the configuration pack the allocation books under and, when the period cannot be allocated as it  stands, why.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **unallocated_income_summary** | **float** | Required | The profit and loss of the valuation point&#39;s period that has not yet been allocated to the partners: what the period&#39;s profit and loss lines, as the allocation bucket set classifies them, would pool, less what the partner allocation has posted for the period. Lines no bucket claims count as unallocated. Must be zero before the valuation point can be finalised. |
| **config_pack_scope** | **str** | Required | The scope of the configuration pack. |
| **config_pack_code** | **str** | Required | The code of the configuration pack. |
| **allocation_problem** | [PartnershipAllocationProblem](PartnershipAllocationProblem.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnershipAccountingValuationPointData import PartnershipAccountingValuationPointData

instance = PartnershipAccountingValuationPointData(
    unallocated_income_summary=0.0,  # required — The profit and loss of the valuation point&#39;s period that has not yet been allocated to the partners: what the period&#39;s profit and loss lines, as the allocation bucket set classifies them, would pool, less what the partner allocation has posted for the period. Lines no bucket claims count as unallocated. Must be zero before the valuation point can be finalised.
    config_pack_scope="...",  # required — The scope of the configuration pack.
    config_pack_code="...",  # required — The code of the configuration pack.
    allocation_problem=PartnershipAllocationProblem(...)  # optional
)
```

- [PartnershipAllocationProblem](PartnershipAllocationProblem.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# PartnershipAllocationProblem

Why the period cannot be allocated to the partners as it stands. The read reports it; the allocation run and the  acceptance refuse with the same failure.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **code** | **str** | Required | The problem. Available values: AllocationRulesNotConfigured, UnbucketedPnl, UnknownDistributionCharacter. |
| **message** | **str** | Required | What is wrong and what to change, naming the accounts, amounts and values concerned. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnershipAllocationProblem import PartnershipAllocationProblem

instance = PartnershipAllocationProblem(
    code="...",  # required — The problem. Available values: AllocationRulesNotConfigured, UnbucketedPnl, UnknownDistributionCharacter.
    message="..."  # required — What is wrong and what to change, naming the accounts, amounts and values concerned.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


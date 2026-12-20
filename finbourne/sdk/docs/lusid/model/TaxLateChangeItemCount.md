# TaxLateChangeItemCount

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **level** | **str** | Required | The level of the tax records. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification. |
| **added** | **int** | Required | The number of items at this level known only as the records stand. |
| **removed** | **int** | Required | The number of items at this level known only when the return was finalised. |
| **changed** | **int** | Required | The number of items at this level whose figures differ. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxLateChangeItemCount import TaxLateChangeItemCount

instance = TaxLateChangeItemCount(
    level="...",  # required — The level of the tax records. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification.
    added=0,  # required — The number of items at this level known only as the records stand.
    removed=0,  # required — The number of items at this level known only when the return was finalised.
    changed=0  # required — The number of items at this level whose figures differ.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


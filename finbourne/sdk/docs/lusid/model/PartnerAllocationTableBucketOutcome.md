# PartnerAllocationTableBucketOutcome

What became of one bucket a partner allocation table holds in a dry run.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **bucket** | **str** | Required | The allocation bucket. |
| **pool_amount** | **float** | Required | The period&#39;s amount in the bucket, signed as the partners&#39; capital moves. |
| **supplied** | **float** | Required | The sum of the table&#39;s rows in the bucket. |
| **remainder** | **float** | Required | The pool amount less the supplied sum, of either sign. Zero for a complete bucket. |
| **complete** | **bool** | Required | Whether the table declares the bucket complete. |
| **remainder_shared_by** | **List[str]** | Required | The investor records who shared the remainder. Empty when there was none. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerAllocationTableBucketOutcome import PartnerAllocationTableBucketOutcome

instance = PartnerAllocationTableBucketOutcome(
    bucket="...",  # required — The allocation bucket.
    pool_amount=0.0,  # required — The period&#39;s amount in the bucket, signed as the partners&#39; capital moves.
    supplied=0.0,  # required — The sum of the table&#39;s rows in the bucket.
    remainder=0.0,  # required — The pool amount less the supplied sum, of either sign. Zero for a complete bucket.
    complete=True,  # required — Whether the table declares the bucket complete.
    remainder_shared_by=  # required — The investor records who shared the remainder. Empty when there was none.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


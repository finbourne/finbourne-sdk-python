# PartnerAllocationTableDryRunResult

The dry run of a partner allocation table: the table as the dry run left it, the period's allocation with the  table's rows applied, and what became of each bucket the table holds. Nothing is booked.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **table** | [PartnerAllocationTable](PartnerAllocationTable.md) | Required | *No description available.* |
| **run** | [PartnerAllocationRunResult](PartnerAllocationRunResult.md) | Required | *No description available.* |
| **buckets** | [List[PartnerAllocationTableBucketOutcome]](PartnerAllocationTableBucketOutcome.md) | Required | What became of each bucket the table holds. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerAllocationTableDryRunResult import PartnerAllocationTableDryRunResult

instance = PartnerAllocationTableDryRunResult(
    table=PartnerAllocationTable(...),  # required
    run=PartnerAllocationRunResult(...),  # required
    buckets=[]  # required — What became of each bucket the table holds.
)
```


## Related Models

- [PartnerAllocationTable](PartnerAllocationTable.md)
- [PartnerAllocationRunResult](PartnerAllocationRunResult.md)
- [PartnerAllocationTableBucketOutcome](PartnerAllocationTableBucketOutcome.md) — used in `buckets`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# PlacementAllocationsToSave

The allocations to save for one placement.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **placement_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **cancel_and_correct** | **bool** | Optional | Whether allocations that already have booked transactions may be changed. When true they are saved like any  other and the transactions booked against the placement&#39;s allocations are cancelled, so a subsequent call to  BookTransactions books corrected ones. When false they are left untouched and reported as skipped.  Defaults to true. |
| **allocations** | [List[AllocationRequest]](AllocationRequest.md) | Required | The allocations to save, as RunAllocationService or RunAllocationServiceWithWeights returned them with any  changes made. Each has to name the placement. One whose identifier carries the \&quot;preview-\&quot; prefix of a dry  run is created under a new identifier; any other has to be an allocation the placement already has, and is  updated. An allocation given without a state has its state set from its quantity. The placement&#39;s  allocations that are not given are left as they are. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PlacementAllocationsToSave import PlacementAllocationsToSave

instance = PlacementAllocationsToSave(
    placement_id=ResourceId(...),  # required
    cancel_and_correct=True,  # optional — Whether allocations that already have booked transactions may be changed. When true they are saved like any  other and the transactions booked against the placement&#39;s allocations are cancelled, so a subsequent call to  BookTransactions books corrected ones. When false they are left untouched and reported as skipped.  Defaults to true.
    allocations=[]  # required — The allocations to save, as RunAllocationService or RunAllocationServiceWithWeights returned them with any  changes made. Each has to name the placement. One whose identifier carries the \&quot;preview-\&quot; prefix of a dry  run is created under a new identifier; any other has to be an allocation the placement already has, and is  updated. An allocation given without a state has its state set from its quantity. The placement&#39;s  allocations that are not given are left as they are.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [AllocationRequest](AllocationRequest.md) — used in `allocations`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


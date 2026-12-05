# SaveAllocationsRequest

The request body for the SaveAllocations endpoint.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **placements** | [List[PlacementAllocationsToSave]](PlacementAllocationsToSave.md) | Required | The placements to save allocations for, each with the full set of allocations it is to hold. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SaveAllocationsRequest import SaveAllocationsRequest

instance = SaveAllocationsRequest(
    placements=[]  # required — The placements to save allocations for, each with the full set of allocations it is to hold.
)
```


## Related Models

- [PlacementAllocationsToSave](PlacementAllocationsToSave.md) — used in `placements`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


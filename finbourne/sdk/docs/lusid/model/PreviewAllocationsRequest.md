# PreviewAllocationsRequest

The request body for the PreviewAllocations endpoint.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **block_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **quantity** | **float** | Required | The quantity that would be placed, which has to be greater than zero. It is allocated as though a placement  of this quantity had been executed in full. |
| **portfolio_weights** | [List[PortfolioWeight]](PortfolioWeight.md) | Optional | The portfolio weights that decide the allocation split between Portfolios. Give them only for a Block that  has no Orders, and leave them out for a Block that has Orders, which is allocated to those Orders.  Weights are relative to each other and are not required to sum to 1 or 100. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PreviewAllocationsRequest import PreviewAllocationsRequest

instance = PreviewAllocationsRequest(
    block_id=ResourceId(...),  # required
    quantity=0.0,  # required — The quantity that would be placed, which has to be greater than zero. It is allocated as though a placement  of this quantity had been executed in full.
    portfolio_weights=[]  # optional — The portfolio weights that decide the allocation split between Portfolios. Give them only for a Block that  has no Orders, and leave them out for a Block that has Orders, which is allocated to those Orders.  Weights are relative to each other and are not required to sum to 1 or 100.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [PortfolioWeight](PortfolioWeight.md) — used in `portfolio_weights`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# ReactivatedNavTypesResponse

The response from reactivating NAV types on a fund. Contains the updated fund and, for each  reactivated follower, the number of valuation points finalised while the follower was dormant.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. |
| **fund** | [Fund](Fund.md) | Required | *No description available.* |
| **catch_up_counts** | [List[NavTypeCatchUp]](NavTypeCatchUp.md) | Optional | For each reactivated follower, the number of valuation points the leader finalised while the follower was dormant. Leaders are not included (they have no catch-up). |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ReactivatedNavTypesResponse import ReactivatedNavTypesResponse

instance = ReactivatedNavTypesResponse(
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime.
    fund=Fund(...),  # required
    catch_up_counts=[],  # optional — For each reactivated follower, the number of valuation points the leader finalised while the follower was dormant. Leaders are not included (they have no catch-up).
    links=[]  # optional
)
```

- [Fund](Fund.md)
- [NavTypeCatchUp](NavTypeCatchUp.md) — used in `catch_up_counts`
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


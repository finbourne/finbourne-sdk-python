# NavTypeCatchUp

The number of valuation points the leader finalised while a follower NAV type was dormant (deactivated).
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **nav_type_code** | **str** | Required | The code of the follower NAV type that was reactivated. |
| **catch_up_count** | **int** | Required | The number of valuation points the leader finalised while this follower NAV type was dormant (deactivated). |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.NavTypeCatchUp import NavTypeCatchUp

instance = NavTypeCatchUp(
    nav_type_code="...",  # required — The code of the follower NAV type that was reactivated.
    catch_up_count=0  # required — The number of valuation points the leader finalised while this follower NAV type was dormant (deactivated).
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


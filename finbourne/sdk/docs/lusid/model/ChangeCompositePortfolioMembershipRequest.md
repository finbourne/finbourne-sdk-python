# ChangeCompositePortfolioMembershipRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **from_date** | **datetime** | Optional | The effective date from which the constituent contributes to the composite portfolio. Defaults to the constituent&#39;s creation date, and must not be later than it, because a constituent contributes its whole history. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ChangeCompositePortfolioMembershipRequest import ChangeCompositePortfolioMembershipRequest

instance = ChangeCompositePortfolioMembershipRequest(
    portfolio_id=ResourceId(...),  # required
    from_date=datetime.now()  # optional — The effective date from which the constituent contributes to the composite portfolio. Defaults to the constituent&#39;s creation date, and must not be later than it, because a constituent contributes its whole history.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


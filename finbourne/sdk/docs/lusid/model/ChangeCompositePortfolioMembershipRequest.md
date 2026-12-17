# ChangeCompositePortfolioMembershipRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **from_date** | **datetime** | Optional | The effective date from which the constituent is a member of the composite portfolio. Defaults to the constituent&#39;s creation date. A date later than the constituent&#39;s creation date is accepted only when the constituent has every sub-holding key of the composite portfolio. The date must not be earlier than the end of an earlier membership of the same constituent. Must not be supplied together with ToDate. |
| **to_date** | **datetime** | Optional | The effective date at which the constituent&#39;s open membership of the composite portfolio ends. When supplied, FromDate must not be supplied. The constituent is a member up to but not including this date, which must be later than the date the membership starts and later than the creation date of the composite portfolio. An end is accepted only when the constituent has every sub-holding key of the composite portfolio. When not supplied, the constituent is added. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ChangeCompositePortfolioMembershipRequest import ChangeCompositePortfolioMembershipRequest

instance = ChangeCompositePortfolioMembershipRequest(
    portfolio_id=ResourceId(...),  # required
    from_date=datetime.now(),  # optional — The effective date from which the constituent is a member of the composite portfolio. Defaults to the constituent&#39;s creation date. A date later than the constituent&#39;s creation date is accepted only when the constituent has every sub-holding key of the composite portfolio. The date must not be earlier than the end of an earlier membership of the same constituent. Must not be supplied together with ToDate.
    to_date=datetime.now()  # optional — The effective date at which the constituent&#39;s open membership of the composite portfolio ends. When supplied, FromDate must not be supplied. The constituent is a member up to but not including this date, which must be later than the date the membership starts and later than the creation date of the composite portfolio. An end is accepted only when the constituent has every sub-holding key of the composite portfolio. When not supplied, the constituent is added.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


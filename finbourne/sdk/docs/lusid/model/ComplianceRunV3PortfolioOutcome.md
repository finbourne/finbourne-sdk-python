# ComplianceRunV3PortfolioOutcome

The outcome of a saved compliance run's result for one portfolio.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **outcome** | **str** | Optional | Available values: Success, Warning, Failure, MissingData, Errored. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3PortfolioOutcome import ComplianceRunV3PortfolioOutcome

instance = ComplianceRunV3PortfolioOutcome(
    portfolio_id=ResourceId(...),  # optional
    outcome="..."  # optional — Available values: Success, Warning, Failure, MissingData, Errored.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


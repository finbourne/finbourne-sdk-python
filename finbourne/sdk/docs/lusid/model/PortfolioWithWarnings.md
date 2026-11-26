# PortfolioWithWarnings

A portfolio together with warnings about its configuration.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio** | [Portfolio](Portfolio.md) | Optional | *No description available.* |
| **warnings** | [List[Warning]](Warning.md) | Optional | *No description available.* |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PortfolioWithWarnings import PortfolioWithWarnings

instance = PortfolioWithWarnings(
    portfolio=Portfolio(...),  # optional
    warnings=[],  # optional
    links=[]  # optional
)
```


## Related Models

- [Portfolio](Portfolio.md)
- [Warning](Warning.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


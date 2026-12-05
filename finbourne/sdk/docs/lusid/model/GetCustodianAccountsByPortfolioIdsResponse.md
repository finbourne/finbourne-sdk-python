# GetCustodianAccountsByPortfolioIdsResponse

The response from getting Custodian Accounts by portfolio id.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **values** | **Dict[str, Optional[List[CustodianAccount]]]** | Optional | The Custodian Accounts of each requested portfolio that has at least one, keyed by the portfolio&#39;s {scope}/{code}. |
| **failed** | [Dict[str, ErrorDetail]](ErrorDetail.md) | Optional | The requested portfolios for which no Custodian Accounts are returned, keyed by the portfolio&#39;s {scope}/{code}, along with the nature of the failure. |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.GetCustodianAccountsByPortfolioIdsResponse import GetCustodianAccountsByPortfolioIdsResponse

instance = GetCustodianAccountsByPortfolioIdsResponse(
    values=,  # optional — The Custodian Accounts of each requested portfolio that has at least one, keyed by the portfolio&#39;s {scope}/{code}.
    failed=ErrorDetail(...),  # optional — The requested portfolios for which no Custodian Accounts are returned, keyed by the portfolio&#39;s {scope}/{code}, along with the nature of the failure.
    links=[]  # optional
)
```

- [ErrorDetail](ErrorDetail.md) — used in `failed`
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


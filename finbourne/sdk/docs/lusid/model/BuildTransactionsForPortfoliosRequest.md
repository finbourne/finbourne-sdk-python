# BuildTransactionsForPortfoliosRequest

The request used to build transactions across a set of transaction portfolios.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_ids** | [List[PortfolioEntityId]](PortfolioEntityId.md) | Required | The transaction portfolios to build transactions for. Each must be a single transaction portfolio, not a portfolio group. Repeated identifiers are built once. |
| **query_parameters** | [TransactionQueryParameters](TransactionQueryParameters.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BuildTransactionsForPortfoliosRequest import BuildTransactionsForPortfoliosRequest

instance = BuildTransactionsForPortfoliosRequest(
    portfolio_ids=[],  # required — The transaction portfolios to build transactions for. Each must be a single transaction portfolio, not a portfolio group. Repeated identifiers are built once.
    query_parameters=TransactionQueryParameters(...)  # required
)
```


## Related Models

- [PortfolioEntityId](PortfolioEntityId.md) — used in `portfolio_ids`
- [TransactionQueryParameters](TransactionQueryParameters.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


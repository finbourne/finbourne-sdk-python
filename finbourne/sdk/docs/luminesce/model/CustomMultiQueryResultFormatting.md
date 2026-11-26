# CustomMultiQueryResultFormatting

How the result of one query of a custom multi-query is exported: formatted as its `gridState` says (as a custom multi-query saved in Workspaces keeps it for each of its queries), and its rows sorted and filtered.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **name** | **str** | Required | The name of the query, as it was given in the custom multi-query (ignoring case) |
| **grid_state** | [ExportGridState](ExportGridState.md) | Optional | *No description available.* |
| **sort_by** | **str** | Optional | Order its rows by these fields, as the &#x60;sortBy&#x60; of &#x60;PUT api/SqlBackground/{executionId}/download&#x60;. Default is null, the sort order of the query itself. |
| **filter** | **str** | Optional | An ODATA filter of its rows, as the &#x60;filter&#x60; of &#x60;PUT api/SqlBackground/{executionId}/download&#x60; |
| **sql_filter** | **str** | Optional | A raw SQL filter of its rows, as the &#x60;sqlFilter&#x60; of &#x60;PUT api/SqlBackground/{executionId}/download&#x60; |
| **features** | **str** | Optional | Any combination of &#x60;none&#x60;, &#x60;sort&#x60;, &#x60;filter&#x60;, &#x60;links&#x60;, &#x60;textAndNumeric&#x60;, &#x60;fullColumnAggregations&#x60;, &#x60;grouping&#x60;, &#x60;columnProperties&#x60;, &#x60;colors&#x60;, separated by commas (e.g. &#x60;sort, filter&#x60;). |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.luminesce.models.CustomMultiQueryResultFormatting import CustomMultiQueryResultFormatting

instance = CustomMultiQueryResultFormatting(
    name="...",  # required — The name of the query, as it was given in the custom multi-query (ignoring case)
    grid_state=ExportGridState(...),  # optional
    sort_by="...",  # optional — Order its rows by these fields, as the &#x60;sortBy&#x60; of &#x60;PUT api/SqlBackground/{executionId}/download&#x60;. Default is null, the sort order of the query itself.
    filter="...",  # optional — An ODATA filter of its rows, as the &#x60;filter&#x60; of &#x60;PUT api/SqlBackground/{executionId}/download&#x60;
    sql_filter="...",  # optional — A raw SQL filter of its rows, as the &#x60;sqlFilter&#x60; of &#x60;PUT api/SqlBackground/{executionId}/download&#x60;
    features="..."  # optional — Any combination of &#x60;none&#x60;, &#x60;sort&#x60;, &#x60;filter&#x60;, &#x60;links&#x60;, &#x60;textAndNumeric&#x60;, &#x60;fullColumnAggregations&#x60;, &#x60;grouping&#x60;, &#x60;columnProperties&#x60;, &#x60;colors&#x60;, separated by commas (e.g. &#x60;sort, filter&#x60;).
)
```

- [ExportGridState](ExportGridState.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


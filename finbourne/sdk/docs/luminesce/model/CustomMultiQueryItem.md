# CustomMultiQueryItem

One query within a Finbourne.Honeycomb.WebApi.BackgroundQueries.MultiQuery.CustomMultiQueryRequest, given as either raw LuminesceSql or a saved query reference.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **name** | **str** | Required | Unique name of the query, of at most 31 characters. Later queries refer to this one&#39;s results as &#x60;@Name&#x60;, and it names the result in any export. |
| **sql** | **str** | Optional | The LuminesceSql to run.  Exactly one of this and &#x60;SavedQuery&#x60; must be given. |
| **saved_query** | **str** | Optional | A key within the Saved Queries (of the Workspaces API) to load the SQL from.  Exactly one of this and &#x60;Sql&#x60; must be given. e.g. &#x60;personal/YourUserId/items/queries/SomeQuery&#x60; or &#x60;shared/SomeWorkspace/items/queries/SomeQuery&#x60;. |
| **is_external_result** | **bool** | Optional | Should the results of this query be fetchable / exported?  If false it is only an intermediate step for later queries. |
| **grid_state** | **object** | Optional | How its result is shown, as the grid saves it (as a Saved Query keeps its &#x60;gridState&#x60;: the grid&#39;s &#x60;context&#x60; and &#x60;table&#x60;), as a custom multi-query saved in Workspaces keeps it for each of its queries. It is only read by an &#x60;export&#x60; that &#x60;includeFormatting&#x60;, formatting the result as a &#x60;gridState&#x60; of the &#x60;queries&#x60; of &#x60;PUT {executionId}/download&#x60; does (so one that cannot be read never stops the queries running otherwise). Not given for a query of a Saved Query, the result is formatted as that Saved Query&#39;s &#x60;gridState&#x60; says; an empty one exports it as it is. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.luminesce.models.CustomMultiQueryItem import CustomMultiQueryItem

instance = CustomMultiQueryItem(
    name="...",  # required — Unique name of the query, of at most 31 characters. Later queries refer to this one&#39;s results as &#x60;@Name&#x60;, and it names the result in any export.
    sql="...",  # optional — The LuminesceSql to run.  Exactly one of this and &#x60;SavedQuery&#x60; must be given.
    saved_query="...",  # optional — A key within the Saved Queries (of the Workspaces API) to load the SQL from.  Exactly one of this and &#x60;Sql&#x60; must be given. e.g. &#x60;personal/YourUserId/items/queries/SomeQuery&#x60; or &#x60;shared/SomeWorkspace/items/queries/SomeQuery&#x60;.
    is_external_result=True,  # optional — Should the results of this query be fetchable / exported?  If false it is only an intermediate step for later queries.
    grid_state=  # optional — How its result is shown, as the grid saves it (as a Saved Query keeps its &#x60;gridState&#x60;: the grid&#39;s &#x60;context&#x60; and &#x60;table&#x60;), as a custom multi-query saved in Workspaces keeps it for each of its queries. It is only read by an &#x60;export&#x60; that &#x60;includeFormatting&#x60;, formatting the result as a &#x60;gridState&#x60; of the &#x60;queries&#x60; of &#x60;PUT {executionId}/download&#x60; does (so one that cannot be read never stops the queries running otherwise). Not given for a query of a Saved Query, the result is formatted as that Saved Query&#39;s &#x60;gridState&#x60; says; an empty one exports it as it is.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


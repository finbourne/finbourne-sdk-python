# AdditionalRecipeResultOfListAggregationBlock

The outcome of valuing the request under one additional recipe. Blocks are alternatives: join them to the  primary result by the groupBy key values, never by row position, and never add a metric across blocks.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **label** | **str** | Optional | The label of the requested element, or &#39;scope/code&#39; of its recipe when none was given. |
| **recipe_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **status** | **str** | Required | &#39;Succeeded&#39; when the block holds a result, &#39;Failed&#39; when the recipe failed while running. Available values: Succeeded, Failed. |
| **result** | [ListAggregationBlock](ListAggregationBlock.md) | Optional | *No description available.* |
| **failure** | [AdditionalRecipeFailure](AdditionalRecipeFailure.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AdditionalRecipeResultOfListAggregationBlock import AdditionalRecipeResultOfListAggregationBlock

instance = AdditionalRecipeResultOfListAggregationBlock(
    label="...",  # optional — The label of the requested element, or &#39;scope/code&#39; of its recipe when none was given.
    recipe_id=ResourceId(...),  # optional
    status="...",  # required — &#39;Succeeded&#39; when the block holds a result, &#39;Failed&#39; when the recipe failed while running. Available values: Succeeded, Failed.
    result=ListAggregationBlock(...),  # optional
    failure=AdditionalRecipeFailure(...)  # optional
)
```

- [ResourceId](ResourceId.md)
- [ListAggregationBlock](ListAggregationBlock.md)
- [AdditionalRecipeFailure](AdditionalRecipeFailure.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


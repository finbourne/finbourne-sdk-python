# AdditionalRecipeReference

A further recipe to value the same request under. Its result is one block of additionalResults.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **recipe_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **label** | **str** | Optional | An optional name for the block, unique within the request ignoring case. Starts with a letter and holds  letters, digits, underscores or hyphens. When omitted the block is labelled &#39;scope/code&#39;. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AdditionalRecipeReference import AdditionalRecipeReference

instance = AdditionalRecipeReference(
    recipe_id=ResourceId(...),  # required
    label="..."  # optional — An optional name for the block, unique within the request ignoring case. Starts with a letter and holds  letters, digits, underscores or hyphens. When omitted the block is labelled &#39;scope/code&#39;.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# ExportFormatting

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **timezone** | **str** | Optional | *No description available.* |
| **locale** | **str** | Optional | *No description available.* |
| **context** | [ExportContext](ExportContext.md) | Optional | *No description available.* |
| **table** | [ExportTable](ExportTable.md) | Optional | *No description available.* |
| **features** | **str** | Optional | Any combination of &#x60;none&#x60;, &#x60;sort&#x60;, &#x60;filter&#x60;, &#x60;links&#x60;, &#x60;textAndNumeric&#x60;, &#x60;fullColumnAggregations&#x60;, &#x60;grouping&#x60;, &#x60;columnProperties&#x60;, &#x60;colors&#x60;, separated by commas (e.g. &#x60;sort, filter&#x60;). |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.luminesce.models.ExportFormatting import ExportFormatting

instance = ExportFormatting(
    timezone="...",  # optional
    locale="...",  # optional
    context=ExportContext(...),  # optional
    table=ExportTable(...),  # optional
    features="..."  # optional — Any combination of &#x60;none&#x60;, &#x60;sort&#x60;, &#x60;filter&#x60;, &#x60;links&#x60;, &#x60;textAndNumeric&#x60;, &#x60;fullColumnAggregations&#x60;, &#x60;grouping&#x60;, &#x60;columnProperties&#x60;, &#x60;colors&#x60;, separated by commas (e.g. &#x60;sort, filter&#x60;).
)
```

- [ExportContext](ExportContext.md)
- [ExportTable](ExportTable.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


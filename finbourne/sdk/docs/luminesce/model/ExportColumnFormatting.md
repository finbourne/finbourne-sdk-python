# ExportColumnFormatting

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **type** | [ExportColumnFormattingType](ExportColumnFormattingType.md) | Required | *No description available.* |
| **col_id** | **str** | Required | *No description available.* |
| **format** | [ExportColumnFormattingFormat](ExportColumnFormattingFormat.md) | Optional | *No description available.* |
| **min_digits** | **int** | Optional | *No description available.* |
| **max_digits** | **int** | Optional | *No description available.* |
| **enabled** | **bool** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.luminesce.models.ExportColumnFormatting import ExportColumnFormatting

instance = ExportColumnFormatting(
    type=ExportColumnFormattingType(...),  # required
    col_id="...",  # required
    format=ExportColumnFormattingFormat(...),  # optional
    min_digits=0,  # optional
    max_digits=0,  # optional
    enabled=True  # optional
)
```


## Related Models

- [ExportColumnFormattingType](ExportColumnFormattingType.md)
- [ExportColumnFormattingFormat](ExportColumnFormattingFormat.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


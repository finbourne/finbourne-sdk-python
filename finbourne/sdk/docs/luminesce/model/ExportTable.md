# ExportTable

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **hidden_columns** | **List[str]** | Optional | *No description available.* |
| **renamed_columns** | **Dict[str, Optional[str]]** | Optional | *No description available.* |
| **formatting** | [List[ExportColumnFormatting]](ExportColumnFormatting.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.luminesce.models.ExportTable import ExportTable

instance = ExportTable(
    hidden_columns=,  # optional
    renamed_columns=,  # optional
    formatting=[]  # optional
)
```

- [ExportColumnFormatting](ExportColumnFormatting.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


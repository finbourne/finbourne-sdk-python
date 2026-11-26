# ExportContext

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **group_by** | [ExportGroupBy](ExportGroupBy.md) | Optional | *No description available.* |
| **values** | [List[ExportAggregate]](ExportAggregate.md) | Optional | *No description available.* |
| **value_placements** | **Dict[str, Optional[str]]** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.luminesce.models.ExportContext import ExportContext

instance = ExportContext(
    group_by=ExportGroupBy(...),  # optional
    values=[],  # optional
    value_placements=  # optional
)
```


## Related Models

- [ExportGroupBy](ExportGroupBy.md)
- [ExportAggregate](ExportAggregate.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


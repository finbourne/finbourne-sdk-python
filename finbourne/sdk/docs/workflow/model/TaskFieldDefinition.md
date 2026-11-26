# TaskFieldDefinition

Defines a Task Definition Field
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **name** | **str** | Required | The name of this Field |
| **type** | **str** | Required | The value type for the field. Available values are: \&quot;String\&quot;, \&quot;Decimal\&quot;, \&quot;DateTime\&quot;, \&quot;Boolean\&quot;) |
| **read_only_states** | [ReadOnlyStates](ReadOnlyStates.md) | Optional | *No description available.* |
| **value_constraints** | [ValueConstraints](ValueConstraints.md) | Optional | *No description available.* |
| **display_name** | **str** | Optional | Display name for field definition |
| **description** | **str** | Optional | Description for field definition |
| **category** | **str** | Optional | Display group for the field. Fields sharing a category are presented together in the UI |
| **contains_url** | **bool** | Optional | Deprecated: use valueFormat \&quot;Url\&quot; instead. A field with containsUrl true is reported with valueFormat \&quot;Url\&quot; |
| **multiline** | **bool** | Optional | Whether the field should be rendered as a multi-line text area |
| **value_format** | **str** | Optional | How the field&#39;s value should be rendered. Available values are: \&quot;Text\&quot;, \&quot;Url\&quot;, \&quot;Formula\&quot;. Defaults to \&quot;Text\&quot; |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.workflow.models.TaskFieldDefinition import TaskFieldDefinition

instance = TaskFieldDefinition(
    name="...",  # required — The name of this Field
    type="...",  # required — The value type for the field. Available values are: \&quot;String\&quot;, \&quot;Decimal\&quot;, \&quot;DateTime\&quot;, \&quot;Boolean\&quot;)
    read_only_states=ReadOnlyStates(...),  # optional
    value_constraints=ValueConstraints(...),  # optional
    display_name="...",  # optional — Display name for field definition
    description="...",  # optional — Description for field definition
    category="...",  # optional — Display group for the field. Fields sharing a category are presented together in the UI
    contains_url=True,  # optional — Deprecated: use valueFormat \&quot;Url\&quot; instead. A field with containsUrl true is reported with valueFormat \&quot;Url\&quot;
    multiline=True,  # optional — Whether the field should be rendered as a multi-line text area
    value_format="..."  # optional — How the field&#39;s value should be rendered. Available values are: \&quot;Text\&quot;, \&quot;Url\&quot;, \&quot;Formula\&quot;. Defaults to \&quot;Text\&quot;
)
```

- [ReadOnlyStates](ReadOnlyStates.md)
- [ValueConstraints](ValueConstraints.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


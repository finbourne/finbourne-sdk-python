# TaskComment

A Comment on a Task. Adding a Comment does not change the state of the Task it is on
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | **UUID** | Required | The unique identifier of the Comment |
| **task_id** | **UUID** | Required | The Id of the Task the Comment is on |
| **text** | **str** | Required | The text of the Comment |
| **version** | [VersionInfo](VersionInfo.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.workflow.models.TaskComment import TaskComment

instance = TaskComment(
    id="...",  # required — The unique identifier of the Comment
    task_id="...",  # required — The Id of the Task the Comment is on
    text="...",  # required — The text of the Comment
    version=VersionInfo(...)  # optional
)
```

- [VersionInfo](VersionInfo.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# ProcessingGroupWorkflowLinkStatus

How the launcher on a Processing Group's workflow compares with the Processing Group.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **state** | **str** | Optional | The state of the launcher that starts the Processing Group&#39;s workflow: NotLinked, WorkflowMissing, LauncherMissing, LauncherOutOfStep or InStep. |
| **message** | **str** | Optional | A short description of the state. |
| **differences** | **List[str]** | Optional | The parts of the launcher that differ from the Processing Group when it is out of step, such as its times, time zone or run-as user. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ProcessingGroupWorkflowLinkStatus import ProcessingGroupWorkflowLinkStatus

instance = ProcessingGroupWorkflowLinkStatus(
    state="...",  # optional — The state of the launcher that starts the Processing Group&#39;s workflow: NotLinked, WorkflowMissing, LauncherMissing, LauncherOutOfStep or InStep.
    message="...",  # optional — A short description of the state.
    differences=  # optional — The parts of the launcher that differ from the Processing Group when it is out of step, such as its times, time zone or run-as user.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


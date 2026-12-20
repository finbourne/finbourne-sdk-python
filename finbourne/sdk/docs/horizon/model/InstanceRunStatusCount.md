# InstanceRunStatusCount

How many runs have one status.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **status** | **str** | Required | The run status: Queued, Started, Completed, Errored or Interrupted. |
| **count** | **int** | Required | The number of runs with that status. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.InstanceRunStatusCount import InstanceRunStatusCount

instance = InstanceRunStatusCount(
    status="...",  # required — The run status: Queued, Started, Completed, Errored or Interrupted.
    count=0  # required — The number of runs with that status.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


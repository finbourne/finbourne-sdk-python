# InstanceRunSummaryListResponse

Run counts by status for each integration instance that ran in the window.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **window_hours** | **int** | Required | The length of the window, in hours, ending now. |
| **values** | [List[InstanceRunSummary]](InstanceRunSummary.md) | Required | One entry per instance with at least one run in the window. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.InstanceRunSummaryListResponse import InstanceRunSummaryListResponse

instance = InstanceRunSummaryListResponse(
    window_hours=0,  # required — The length of the window, in hours, ending now.
    values=[]  # required — One entry per instance with at least one run in the window.
)
```

- [InstanceRunSummary](InstanceRunSummary.md) — used in `values`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


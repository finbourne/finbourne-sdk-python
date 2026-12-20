# InstanceRunCounts

Run counts of one instance.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **total** | **int** | Required | The number of runs in the window: the sum of the status counts. |
| **status_counts** | [List[InstanceRunStatusCount]](InstanceRunStatusCount.md) | Required | The number of runs in each status that has at least one, most frequent first. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.InstanceRunCounts import InstanceRunCounts

instance = InstanceRunCounts(
    total=0,  # required — The number of runs in the window: the sum of the status counts.
    status_counts=[]  # required — The number of runs in each status that has at least one, most frequent first.
)
```

- [InstanceRunStatusCount](InstanceRunStatusCount.md) — used in `status_counts`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


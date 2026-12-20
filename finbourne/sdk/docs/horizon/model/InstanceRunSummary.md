# InstanceRunSummary

The runs of one integration instance in the window.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **integration_type** | **str** | Required | The integration type of the instance. |
| **instance_id** | **str** | Required | The identifier of the instance. |
| **run_summary** | [InstanceRunCounts](InstanceRunCounts.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.InstanceRunSummary import InstanceRunSummary

instance = InstanceRunSummary(
    integration_type="...",  # required — The integration type of the instance.
    instance_id="...",  # required — The identifier of the instance.
    run_summary=InstanceRunCounts(...)  # required
)
```

- [InstanceRunCounts](InstanceRunCounts.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


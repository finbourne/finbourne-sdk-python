# RecResultAdoptedBy

The later instance that has taken over the review of an open exception, and its latest run that holds it.  List an instance's adopted results by review.adoptedBy.instanceId. Test for an adopter with exists or not exists.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instance_id** | [RecInstanceId](RecInstanceId.md) | Required | *No description available.* |
| **as_at_instantiated** | **datetime** | Required | The asAtInstantiated of the instance that adopted the result. Filterable and sortable. A null sorts last in either direction. |
| **run_number** | **int** | Required | The latest run of the adopting instance that holds the result. Filterable and sortable. A null sorts last in either direction. |
| **run_as_at** | **datetime** | Required | The asAt of that run. Filterable and sortable. A null sorts last in either direction. |
| **carried_forward_duration** | **str** | Required | runAsAt minus this result&#39;s own runAsAt, as an ISO 8601 duration. Added to streak.openStreak.age, it gives how long the exception has been outstanding. Filterable against ISO 8601 durations, such as gt P2D, and sortable. A null sorts last in either direction. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecResultAdoptedBy import RecResultAdoptedBy

instance = RecResultAdoptedBy(
    instance_id=RecInstanceId(...),  # required
    as_at_instantiated=datetime.now(),  # required — The asAtInstantiated of the instance that adopted the result. Filterable and sortable. A null sorts last in either direction.
    run_number=0,  # required — The latest run of the adopting instance that holds the result. Filterable and sortable. A null sorts last in either direction.
    run_as_at=datetime.now(),  # required — The asAt of that run. Filterable and sortable. A null sorts last in either direction.
    carried_forward_duration="..."  # required — runAsAt minus this result&#39;s own runAsAt, as an ISO 8601 duration. Added to streak.openStreak.age, it gives how long the exception has been outstanding. Filterable against ISO 8601 durations, such as gt P2D, and sortable. A null sorts last in either direction.
)
```


## Related Models

- [RecInstanceId](RecInstanceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


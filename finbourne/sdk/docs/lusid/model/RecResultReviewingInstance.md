# RecResultReviewingInstance

The instance whose review a result is in, or was last in: the instance in review.adoptedBy when the result is adopted, otherwise the result's own instance.  Always populated. It does not change when that instance locks.  List everything in an instance's review, its own results and those it adopted, by review.reviewingInstance.instanceId.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instance_id** | [RecInstanceId](RecInstanceId.md) | Required | *No description available.* |
| **as_at_instantiated** | **datetime** | Required | The asAtInstantiated of that instance. Filterable and sortable. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecResultReviewingInstance import RecResultReviewingInstance

instance = RecResultReviewingInstance(
    instance_id=RecInstanceId(...),  # required
    as_at_instantiated=datetime.now()  # required — The asAtInstantiated of that instance. Filterable and sortable.
)
```


## Related Models

- [RecInstanceId](RecInstanceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


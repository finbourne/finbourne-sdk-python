# RecInstanceNextAbsent

The first later instance whose latest run did not produce an exception, and that run.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instance_id** | [RecInstanceId](RecInstanceId.md) | Required | *No description available.* |
| **run_number** | **int** | Required | The run of that instance that did not produce the exception. |
| **run_as_at** | **datetime** | Required | The asAt datetime of that run, which is when the engine found that the exception was not produced. Filterable. |
| **dates_reconciled** | [RecDatesReconciled](RecDatesReconciled.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecInstanceNextAbsent import RecInstanceNextAbsent

instance = RecInstanceNextAbsent(
    instance_id=RecInstanceId(...),  # required
    run_number=0,  # required — The run of that instance that did not produce the exception.
    run_as_at=datetime.now(),  # required — The asAt datetime of that run, which is when the engine found that the exception was not produced. Filterable.
    dates_reconciled=RecDatesReconciled(...)  # required
)
```


## Related Models

- [RecInstanceId](RecInstanceId.md)
- [RecDatesReconciled](RecDatesReconciled.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


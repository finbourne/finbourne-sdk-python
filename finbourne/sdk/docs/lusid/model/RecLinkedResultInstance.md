# RecLinkedResultInstance

The home instance of a linked result, with its asAtInstantiated.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instance_id** | [RecInstanceId](RecInstanceId.md) | Required | *No description available.* |
| **as_at_instantiated** | **datetime** | Required | The asAtInstantiated of the linked result&#39;s home instance, so the instance can be labelled without a lookup. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecLinkedResultInstance import RecLinkedResultInstance

instance = RecLinkedResultInstance(
    instance_id=RecInstanceId(...),  # required
    as_at_instantiated=datetime.now()  # required — The asAtInstantiated of the linked result&#39;s home instance, so the instance can be labelled without a lookup.
)
```


## Related Models

- [RecInstanceId](RecInstanceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


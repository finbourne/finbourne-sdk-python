# BatchReviewAdoptedRecResult

A result of an earlier instance that the batch item's instance has adopted, named by its id in its home instance.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **rec_result_id** | **str** | Required | The result&#39;s id within its home instance, e.g. &#39;Holding-break-3&#39;. |
| **instance_id** | [RecInstanceId](RecInstanceId.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BatchReviewAdoptedRecResult import BatchReviewAdoptedRecResult

instance = BatchReviewAdoptedRecResult(
    rec_result_id="...",  # required — The result&#39;s id within its home instance, e.g. &#39;Holding-break-3&#39;.
    instance_id=RecInstanceId(...)  # required
)
```

- [RecInstanceId](RecInstanceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


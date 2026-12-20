# AllocationEventBatchReceiptRequest

The request used to record cash received from several investors against one booked capital call.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **receipts** | [List[AllocationEventReceiptRequest]](AllocationEventReceiptRequest.md) | Required | The receipts to record, between 1 and 500. Each carries a reference, and each is from a different investor record. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventBatchReceiptRequest import AllocationEventBatchReceiptRequest

instance = AllocationEventBatchReceiptRequest(
    receipts=[]  # required — The receipts to record, between 1 and 500. Each carries a reference, and each is from a different investor record.
)
```


## Related Models

- [AllocationEventReceiptRequest](AllocationEventReceiptRequest.md) — used in `receipts`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


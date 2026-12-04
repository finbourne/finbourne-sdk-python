# AllocationEventReverseRequest

The request used to reverse a booked Allocation Event: why, and when the mirror postings are dated.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **reason** | **str** | Required | Why the booked event is being reversed. |
| **effective_at** | **datetime** | Optional | The date to post the mirror entries at. Defaults to the original event date unless that period is closed, when it defaults to the current date. |
| **backdated** | **bool** | Optional | Whether to post the mirror entries at the original event date even when that period is closed. Defaults to false. |
| **receipt_reference** | **str** | Optional | The reference, or posting id, of a cure receipt on the event to reverse instead of the event: the defaulter&#39;s receipt against its defaulted receivable. Its cash becomes a refund payable to the defaulter and the Default&#39;s defaulted receivable and overcall are restored. Refused while a refund payment the cure gave rise to stands. |
| **refund_payment_reference** | **str** | Optional | The reference of a refund payment on the event to reverse instead of the event: the refund becomes payable again and its cash comes back into the books. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventReverseRequest import AllocationEventReverseRequest

instance = AllocationEventReverseRequest(
    reason="...",  # required — Why the booked event is being reversed.
    effective_at=datetime.now(),  # optional — The date to post the mirror entries at. Defaults to the original event date unless that period is closed, when it defaults to the current date.
    backdated=True,  # optional — Whether to post the mirror entries at the original event date even when that period is closed. Defaults to false.
    receipt_reference="...",  # optional — The reference, or posting id, of a cure receipt on the event to reverse instead of the event: the defaulter&#39;s receipt against its defaulted receivable. Its cash becomes a refund payable to the defaulter and the Default&#39;s defaulted receivable and overcall are restored. Refused while a refund payment the cure gave rise to stands.
    refund_payment_reference="..."  # optional — The reference of a refund payment on the event to reverse instead of the event: the refund becomes payable again and its cash comes back into the books.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


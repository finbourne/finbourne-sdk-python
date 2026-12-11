# SetSequencePurposeRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **purpose** | **str** | Optional | What the values of the sequence are intended to be used for. Replaces any purpose the sequence already has. Leave out or set to null to clear the purpose. Available values: TransactionId, SettlementInstructionId, OrderId, BlockId, PlacementId, ExecutionId, AllocationId, PaymentInstructionId, PaymentRecordId. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SetSequencePurposeRequest import SetSequencePurposeRequest

instance = SetSequencePurposeRequest(
    purpose="..."  # optional — What the values of the sequence are intended to be used for. Replaces any purpose the sequence already has. Leave out or set to null to clear the purpose. Available values: TransactionId, SettlementInstructionId, OrderId, BlockId, PlacementId, ExecutionId, AllocationId, PaymentInstructionId, PaymentRecordId.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


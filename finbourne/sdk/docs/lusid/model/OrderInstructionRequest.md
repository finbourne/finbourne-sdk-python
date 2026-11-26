# OrderInstructionRequest

A request to create or update a Order Instruction.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **created_date** | **datetime** | Required | The active date of this order instruction. |
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **instrument_identifiers** | **Dict[str, Optional[str]]** | Optional | The instrument ordered. |
| **quantity** | **float** | Optional | The quantity of given instrument. |
| **weight** | **float** | Optional | The proportion of the total portfolio value. |
| **price** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **properties** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | Client-defined properties associated with this execution. |
| **amount** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **instruction_type** | **str** | Optional | Whether the instruction is a change to the holding or a target for it, one of: Change, Target. Defaults to Target for a weight-only instruction and to Change otherwise. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.OrderInstructionRequest import OrderInstructionRequest

instance = OrderInstructionRequest(
    id=ResourceId(...),  # required
    created_date=datetime.now(),  # required — The active date of this order instruction.
    portfolio_id=ResourceId(...),  # optional
    instrument_identifiers=,  # optional — The instrument ordered.
    quantity=0.0,  # optional — The quantity of given instrument.
    weight=0.0,  # optional — The proportion of the total portfolio value.
    price=CurrencyAndAmount(...),  # optional
    properties=PerpetualProperty(...),  # optional — Client-defined properties associated with this execution.
    amount=CurrencyAndAmount(...),  # optional
    instruction_type="..."  # optional — Whether the instruction is a change to the holding or a target for it, one of: Change, Target. Defaults to Target for a weight-only instruction and to Change otherwise.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [PerpetualProperty](PerpetualProperty.md) — used in `properties`
- [CurrencyAndAmount](CurrencyAndAmount.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


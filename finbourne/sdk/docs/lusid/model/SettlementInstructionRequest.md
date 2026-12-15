# SettlementInstructionRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **settlement_instruction_id** | **str** | Required | The instruction identifier. Unique within the portfolio. |
| **transaction_id** | **str** | Required | The ID for the transaction being instructed. |
| **settlement_category** | **str** | Required | A category representing the set of movement types that this instruction applies to. Available values: StockSettlement, CashSettlement, DeferredCashReceipt. |
| **instruction_type** | **str** | Optional | The type of instruction which can be Complete or CancelAutomatic. Complete means that the instruction is intended to completely settle a settlement bucket. CancelAutomatic means that it is intended to cancel Automatic settlement. Available values: Complete, CancelAutomatic, Partial. |
| **instrument_identifiers** | **Dict[str, Optional[str]]** | Required | A set of instrument identifiers that can resolve the settlement instruction to a unique instrument. |
| **contractual_settlement_date** | **datetime** | Optional | The contractual settlement date. Used to match the instruction to the correct settlement bucket. Required when the portfolio&#39;s settlement method for the instruction&#39;s settlement category is Automatic, or when that category has an override settlement method, whatever value the override returns and whatever the transaction type. An instruction without the date is then refused. The date can be left out only when the settlement method for the category is Instructed and the category has no override settlement method. An instruction of type CancelAutomatic always needs the date, and it must equal the actual settlement date. A date that differs from the transaction&#39;s settlement date is accepted, but the instruction then does not match the settlement bucket and does not settle it. |
| **actual_settlement_date** | **datetime** | Required | The date that settlement takes place. |
| **units** | **float** | Required | The number of units for the instruction. |
| **sub_holding_key_overrides** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | Allows one or more sub-holding keys to be overridden for any movement being settled by an instruction. Providing a key and value will set the sub-holding key to the specified value; Providing a key only will nullify the sub-holding key. Not referenced sub-holding keys will not be impacted.  |
| **custodian_account_override** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **instruction_to_portfolio_rate** | **float** | Optional | The exchange rate between the Settlement Instruction and Portfolio. |
| **settlement_in_lieu** | [SettlementInLieu](SettlementInLieu.md) | Optional | *No description available.* |
| **properties** | [List[PerpetualProperty]](PerpetualProperty.md) | Optional | A list of unique settlement instruction properties and associated values to store for the instruction. Each property must be from the &#39;SettlementInstruction&#39; domain. |
| **apply_tolerance** | **bool** | Optional | Whether the portfolio&#39;s settlement tolerance may be applied to this instruction. If not provided, a new instruction defaults to true and an existing instruction keeps its current value. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SettlementInstructionRequest import SettlementInstructionRequest

instance = SettlementInstructionRequest(
    settlement_instruction_id="...",  # required — The instruction identifier. Unique within the portfolio.
    transaction_id="...",  # required — The ID for the transaction being instructed.
    settlement_category="...",  # required — A category representing the set of movement types that this instruction applies to. Available values: StockSettlement, CashSettlement, DeferredCashReceipt.
    instruction_type="...",  # optional — The type of instruction which can be Complete or CancelAutomatic. Complete means that the instruction is intended to completely settle a settlement bucket. CancelAutomatic means that it is intended to cancel Automatic settlement. Available values: Complete, CancelAutomatic, Partial.
    instrument_identifiers=,  # required — A set of instrument identifiers that can resolve the settlement instruction to a unique instrument.
    contractual_settlement_date=datetime.now(),  # optional — The contractual settlement date. Used to match the instruction to the correct settlement bucket. Required when the portfolio&#39;s settlement method for the instruction&#39;s settlement category is Automatic, or when that category has an override settlement method, whatever value the override returns and whatever the transaction type. An instruction without the date is then refused. The date can be left out only when the settlement method for the category is Instructed and the category has no override settlement method. An instruction of type CancelAutomatic always needs the date, and it must equal the actual settlement date. A date that differs from the transaction&#39;s settlement date is accepted, but the instruction then does not match the settlement bucket and does not settle it.
    actual_settlement_date=datetime.now(),  # required — The date that settlement takes place.
    units=0.0,  # required — The number of units for the instruction.
    sub_holding_key_overrides=PerpetualProperty(...),  # optional — Allows one or more sub-holding keys to be overridden for any movement being settled by an instruction. Providing a key and value will set the sub-holding key to the specified value; Providing a key only will nullify the sub-holding key. Not referenced sub-holding keys will not be impacted. 
    custodian_account_override=ResourceId(...),  # optional
    instruction_to_portfolio_rate=0.0,  # optional — The exchange rate between the Settlement Instruction and Portfolio.
    settlement_in_lieu=SettlementInLieu(...),  # optional
    properties=[],  # optional — A list of unique settlement instruction properties and associated values to store for the instruction. Each property must be from the &#39;SettlementInstruction&#39; domain.
    apply_tolerance=True  # optional — Whether the portfolio&#39;s settlement tolerance may be applied to this instruction. If not provided, a new instruction defaults to true and an existing instruction keeps its current value.
)
```

- [PerpetualProperty](PerpetualProperty.md) — used in `sub_holding_key_overrides`
- [ResourceId](ResourceId.md)
- [SettlementInLieu](SettlementInLieu.md)
- [PerpetualProperty](PerpetualProperty.md) — used in `properties`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# WithholdingTaxClaimInstructionCorrection

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instruction_id** | **str** | Required | The id of the settlement instruction. |
| **kind** | **str** | Required | What the instruction is after the write: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. For a deletion: what it was before. Available values: Receipt, WriteOff, HeldConfirmation. |
| **type** | **str** | Required | What the write changed: AmountChanged, DateChanged, Cancelled, Reactivated when a cancelled instruction was made active again, Deleted when the instruction was deleted or a write put it on another transaction or another claim, Rebooked when it was booked on the claim again after that, or KindChanged when it became a receipt, a write-off or a confirmation of held cash. Available values: AmountChanged, DateChanged, Cancelled, Reactivated, Deleted, Rebooked, KindChanged. |
| **modified_as_at** | **datetime** | Required | The asAt datetime at which the write was entered. |
| **amount_before** | **float** | Optional | For AmountChanged and Deleted: the amount that the instruction stated before the write, in the claim currency. Null when it stated none, and for any other type. |
| **amount_after** | **float** | Optional | For AmountChanged and Rebooked: the amount that the instruction states after the write, in the claim currency. Null when it states none, and for any other type. |
| **date_before** | **datetime** | Optional | For DateChanged and Deleted: the actual settlement datetime of the instruction before the write. Null for any other type. |
| **date_after** | **datetime** | Optional | For DateChanged and Rebooked: the actual settlement datetime of the instruction after the write. Null for any other type. |
| **kind_before** | **str** | Optional | For KindChanged: what the instruction was before the write. Kind then gives what it is after. Null for any other type. Available values: Receipt, WriteOff, HeldConfirmation. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaimInstructionCorrection import WithholdingTaxClaimInstructionCorrection

instance = WithholdingTaxClaimInstructionCorrection(
    instruction_id="...",  # required — The id of the settlement instruction.
    kind="...",  # required — What the instruction is after the write: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. For a deletion: what it was before. Available values: Receipt, WriteOff, HeldConfirmation.
    type="...",  # required — What the write changed: AmountChanged, DateChanged, Cancelled, Reactivated when a cancelled instruction was made active again, Deleted when the instruction was deleted or a write put it on another transaction or another claim, Rebooked when it was booked on the claim again after that, or KindChanged when it became a receipt, a write-off or a confirmation of held cash. Available values: AmountChanged, DateChanged, Cancelled, Reactivated, Deleted, Rebooked, KindChanged.
    modified_as_at=datetime.now(),  # required — The asAt datetime at which the write was entered.
    amount_before=0.0,  # optional — For AmountChanged and Deleted: the amount that the instruction stated before the write, in the claim currency. Null when it stated none, and for any other type.
    amount_after=0.0,  # optional — For AmountChanged and Rebooked: the amount that the instruction states after the write, in the claim currency. Null when it states none, and for any other type.
    date_before=datetime.now(),  # optional — For DateChanged and Deleted: the actual settlement datetime of the instruction before the write. Null for any other type.
    date_after=datetime.now(),  # optional — For DateChanged and Rebooked: the actual settlement datetime of the instruction after the write. Null for any other type.
    kind_before="..."  # optional — For KindChanged: what the instruction was before the write. Kind then gives what it is after. Null for any other type. Available values: Receipt, WriteOff, HeldConfirmation.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


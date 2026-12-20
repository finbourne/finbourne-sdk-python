# WithholdingTaxClaimInstruction

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instruction_id** | **str** | Required | The id of the settlement instruction. |
| **kind** | **str** | Required | What the instruction is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. |
| **amount** | **float** | Optional | The amount that the instruction states, in the claim currency. For a receipt in another currency that states no amount in the claim currency: the amount that LUSID applied to this claim, or null when LUSID did not apply it. |
| **var_date** | **datetime** | Required | The actual settlement datetime of the instruction. |
| **status** | **str** | Required | What LUSID did with the instruction: Applied, Rejected when LUSID refused it on the claim, Invalid when LUSID could not put it on the claim, or Inactive when it was cancelled. Available values: Applied, Rejected, Invalid, Inactive. |
| **problem_code** | **str** | Optional | Why LUSID did not apply the instruction. Null when the instruction is Applied or Inactive. |
| **reason_code** | **str** | Optional | The reason code of a write-off or of a confirmation of held cash. Null for a receipt. |
| **paid_currency** | **str** | Optional | The currency of the cash paid, for a receipt in another currency than the claim currency. Null otherwise. |
| **paid_amount** | **float** | Optional | The cash paid, in the paid currency, for a receipt in another currency than the claim currency. Null otherwise. |
| **custodian_account_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **applied_amount** | **float** | Optional | The amount of the instruction that LUSID applied to the claim, in the claim currency, with the sign of the claim amount. A receipt applies in full: what the claim cannot take of it is held, and is also in the held amount. A write-off applies no more than the claim owed, and a confirmation of held cash no more than the claim held. An instruction that names more than one claim shows on each claim the amount that LUSID applied to that claim. Zero when the instruction is not Applied. Null when LUSID has no record of the amount, or shared a receipt between a claim owed to the portfolio and a claim that it owes. |
| **held_amount** | **float** | Optional | The part of the applied amount that the claim holds beyond its amount, in the claim currency: the part of a receipt for more than the claim owed. The applied amount less the held amount is what a receipt settled of the claim. A confirmation of held cash takes cash that is already in the held amount of a receipt, and does not lower it. Zero when the claim holds none of it. Null when LUSID has no record of the amount, or shared a receipt between a claim owed to the portfolio and a claim that it owes. |
| **parts** | [List[WithholdingTaxClaimInstructionPart]](WithholdingTaxClaimInstructionPart.md) | Required | The applied and the held amount of the instruction on each part of the claim. A part on which the instruction has neither amount has no entry. Empty when the applied amount and the held amount are zero or null. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaimInstruction import WithholdingTaxClaimInstruction

instance = WithholdingTaxClaimInstruction(
    instruction_id="...",  # required — The id of the settlement instruction.
    kind="...",  # required — What the instruction is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation.
    amount=0.0,  # optional — The amount that the instruction states, in the claim currency. For a receipt in another currency that states no amount in the claim currency: the amount that LUSID applied to this claim, or null when LUSID did not apply it.
    var_date=datetime.now(),  # required — The actual settlement datetime of the instruction.
    status="...",  # required — What LUSID did with the instruction: Applied, Rejected when LUSID refused it on the claim, Invalid when LUSID could not put it on the claim, or Inactive when it was cancelled. Available values: Applied, Rejected, Invalid, Inactive.
    problem_code="...",  # optional — Why LUSID did not apply the instruction. Null when the instruction is Applied or Inactive.
    reason_code="...",  # optional — The reason code of a write-off or of a confirmation of held cash. Null for a receipt.
    paid_currency="...",  # optional — The currency of the cash paid, for a receipt in another currency than the claim currency. Null otherwise.
    paid_amount=0.0,  # optional — The cash paid, in the paid currency, for a receipt in another currency than the claim currency. Null otherwise.
    custodian_account_id=ResourceId(...),  # optional
    applied_amount=0.0,  # optional — The amount of the instruction that LUSID applied to the claim, in the claim currency, with the sign of the claim amount. A receipt applies in full: what the claim cannot take of it is held, and is also in the held amount. A write-off applies no more than the claim owed, and a confirmation of held cash no more than the claim held. An instruction that names more than one claim shows on each claim the amount that LUSID applied to that claim. Zero when the instruction is not Applied. Null when LUSID has no record of the amount, or shared a receipt between a claim owed to the portfolio and a claim that it owes.
    held_amount=0.0,  # optional — The part of the applied amount that the claim holds beyond its amount, in the claim currency: the part of a receipt for more than the claim owed. The applied amount less the held amount is what a receipt settled of the claim. A confirmation of held cash takes cash that is already in the held amount of a receipt, and does not lower it. Zero when the claim holds none of it. Null when LUSID has no record of the amount, or shared a receipt between a claim owed to the portfolio and a claim that it owes.
    parts=[]  # required — The applied and the held amount of the instruction on each part of the claim. A part on which the instruction has neither amount has no entry. Empty when the applied amount and the held amount are zero or null.
)
```

- [ResourceId](ResourceId.md)
- [WithholdingTaxClaimInstructionPart](WithholdingTaxClaimInstructionPart.md) — used in `parts`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


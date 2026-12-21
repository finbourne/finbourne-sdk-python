# ValuationPointSettlementActivity

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **journal_entry_action** | **str** | Required | Default for activity settled in the period. Reversal and TrueUp for the correction of activity dated in a period accepted before it: what was reported and is no longer so, and what replaced it. Available values: Default, Reversal, TrueUp. |
| **accounting_date** | **datetime** | Required | The activity date of a Default row. The start of the period a Reversal or TrueUp row is reported in. |
| **original_valuation_point_code** | **str** | Optional | The valuation point whose period contains the activity date of a Reversal or TrueUp row. Not populated for a Default row. |
| **correction_reason** | **str** | Optional | Why a Reversal or TrueUp row is reported: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAdded, EventAmended, EventCancelled or EntitlementChanged. EventAdded is an event that did not exist when the period was accepted, and EventAmended one that did and has changed since. Not populated for a Default row. Available values: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAmended, EventCancelled, EntitlementChanged, EventAdded. |
| **settlement_currency** | **str** | Optional | The ISO code of the currency the cash settled in. For a settlement in lieu this is the currency paid. |
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **settlement_activity** | [SettlementActivity](SettlementActivity.md) | Required | *No description available.* |
| **properties** | [Dict[str, ModelProperty]](ModelProperty.md) | Optional | The requested properties of the instrument the activity settles, and of its portfolio. Not populated when none are asked for. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ValuationPointSettlementActivity import ValuationPointSettlementActivity

instance = ValuationPointSettlementActivity(
    journal_entry_action="...",  # required — Default for activity settled in the period. Reversal and TrueUp for the correction of activity dated in a period accepted before it: what was reported and is no longer so, and what replaced it. Available values: Default, Reversal, TrueUp.
    accounting_date=datetime.now(),  # required — The activity date of a Default row. The start of the period a Reversal or TrueUp row is reported in.
    original_valuation_point_code="...",  # optional — The valuation point whose period contains the activity date of a Reversal or TrueUp row. Not populated for a Default row.
    correction_reason="...",  # optional — Why a Reversal or TrueUp row is reported: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAdded, EventAmended, EventCancelled or EntitlementChanged. EventAdded is an event that did not exist when the period was accepted, and EventAmended one that did and has changed since. Not populated for a Default row. Available values: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAmended, EventCancelled, EntitlementChanged, EventAdded.
    settlement_currency="...",  # optional — The ISO code of the currency the cash settled in. For a settlement in lieu this is the currency paid.
    portfolio_id=ResourceId(...),  # required
    settlement_activity=SettlementActivity(...),  # required
    properties=ModelProperty(...)  # optional — The requested properties of the instrument the activity settles, and of its portfolio. Not populated when none are asked for.
)
```

- [ResourceId](ResourceId.md)
- [SettlementActivity](SettlementActivity.md)
- [ModelProperty](ModelProperty.md) — used in `properties`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


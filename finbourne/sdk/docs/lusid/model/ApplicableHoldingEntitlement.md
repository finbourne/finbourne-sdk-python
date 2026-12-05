# ApplicableHoldingEntitlement

What a holding entitlement booked in a portfolio, or why it booked nothing.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **holding_entitlement_id** | **str** | Required | *No description available.* |
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **holding_entitlement_portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **holding_id** | **int** | Required | *No description available.* |
| **instrument_scope** | **str** | Required | *No description available.* |
| **lusid_instrument_id** | **str** | Required | *No description available.* |
| **ex_date** | **datetime** | Required | *No description available.* |
| **status** | **str** | Required | *No description available.* |
| **transactions** | [List[Transaction]](Transaction.md) | Optional | *No description available.* |
| **diagnostics** | [List[TransactionDiagnostics]](TransactionDiagnostics.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ApplicableHoldingEntitlement import ApplicableHoldingEntitlement

instance = ApplicableHoldingEntitlement(
    holding_entitlement_id="...",  # required
    portfolio_id=ResourceId(...),  # required
    holding_entitlement_portfolio_id=ResourceId(...),  # required
    holding_id=0,  # required
    instrument_scope="...",  # required
    lusid_instrument_id="...",  # required
    ex_date=datetime.now(),  # required
    status="...",  # required
    transactions=[],  # optional
    diagnostics=[]  # optional
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [Transaction](Transaction.md)
- [TransactionDiagnostics](TransactionDiagnostics.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


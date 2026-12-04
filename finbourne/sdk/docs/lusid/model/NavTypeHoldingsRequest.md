# NavTypeHoldingsRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **nav_type_code** | **str** | Optional | The code of the NAV type whose holdings are set. When not provided the primary NAV type is used. |
| **holdings** | [List[AdjustHoldingRequest]](AdjustHoldingRequest.md) | Required | The complete set of target holdings for the NAV type&#39;s derived portfolio. |
| **reconciliation_methods** | **List[str]** | Optional | Optional parameter for specifying a reconciliation method: e.g. FxForward. Available values: FxForward. |
| **override_movement_name** | **str** | Optional | Optional parameter to override movement name for the set holdings. |
| **override_offset_movement_name** | **str** | Optional | Optional parameter to create an additional offset movement for the set holdings with this new name and transaction type: CarryAsPnl. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.NavTypeHoldingsRequest import NavTypeHoldingsRequest

instance = NavTypeHoldingsRequest(
    nav_type_code="...",  # optional — The code of the NAV type whose holdings are set. When not provided the primary NAV type is used.
    holdings=[],  # required — The complete set of target holdings for the NAV type&#39;s derived portfolio.
    reconciliation_methods=,  # optional — Optional parameter for specifying a reconciliation method: e.g. FxForward. Available values: FxForward.
    override_movement_name="...",  # optional — Optional parameter to override movement name for the set holdings.
    override_offset_movement_name="..."  # optional — Optional parameter to create an additional offset movement for the set holdings with this new name and transaction type: CarryAsPnl.
)
```

- [AdjustHoldingRequest](AdjustHoldingRequest.md) — used in `holdings`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


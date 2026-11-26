# FacilityReseedFlow

A draw or repayment booked on a Facility, as a re-seed reads it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **event** | **str** | Required | The event that booked the draw or repayment. |
| **var_date** | **datetime** | Required | The date the draw or repayment takes effect. |
| **amount** | **float** | Required | The amount drawn or repaid. |
| **currency** | **str** | Required | The currency the amount was booked in. |
| **is_draw** | **bool** | Required | Whether the flow draws the Facility rather than repaying it. |
| **allocation_map_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **structure_member_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **reason** | **str** | Optional | Why the flow cannot be attributed to the Fund: its allocation map&#39;s structureMemberId is not the map&#39;s member fund. Present for an unattributable flow. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FacilityReseedFlow import FacilityReseedFlow

instance = FacilityReseedFlow(
    event="...",  # required — The event that booked the draw or repayment.
    var_date=datetime.now(),  # required — The date the draw or repayment takes effect.
    amount=0.0,  # required — The amount drawn or repaid.
    currency="...",  # required — The currency the amount was booked in.
    is_draw=True,  # required — Whether the flow draws the Facility rather than repaying it.
    allocation_map_id=ResourceId(...),  # optional
    structure_member_id=ResourceId(...),  # optional
    reason="..."  # optional — Why the flow cannot be attributed to the Fund: its allocation map&#39;s structureMemberId is not the map&#39;s member fund. Present for an unattributable flow.
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


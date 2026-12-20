# ComplianceRunV3BreakdownItem

An item that went into a group of a V3 compliance rule breakdown.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **type** | **str** | Optional | Available values: Holding, Order. |
| **instrument_id** | **str** | Optional | *No description available.* |
| **holding_id** | **str** | Optional | *No description available.* |
| **order_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **holding_type** | **str** | Optional | *No description available.* |
| **instrument_type** | **str** | Optional | *No description available.* |
| **properties** | **Dict[str, Optional[object]]** | Optional | *No description available.* |
| **pv_in_report_ccy** | **float** | Optional | *No description available.* |
| **exposure_in_report_ccy** | **float** | Optional | *No description available.* |
| **units** | **float** | Optional | *No description available.* |
| **counted** | **bool** | Optional | *No description available.* |
| **not_counted_by** | **str** | Optional | Available values: MeasureFilter, MissingData, OtherLeg. |
| **contribution** | **float** | Optional | *No description available.* |
| **share_of_group** | **float** | Optional | *No description available.* |
| **share_of_denominator** | **float** | Optional | *No description available.* |
| **denominator_contribution** | **float** | Optional | *No description available.* |
| **decisive** | **bool** | Optional | *No description available.* |
| **reason** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3BreakdownItem import ComplianceRunV3BreakdownItem

instance = ComplianceRunV3BreakdownItem(
    type="...",  # optional — Available values: Holding, Order.
    instrument_id="...",  # optional
    holding_id="...",  # optional
    order_id=ResourceId(...),  # optional
    holding_type="...",  # optional
    instrument_type="...",  # optional
    properties=,  # optional
    pv_in_report_ccy=0.0,  # optional
    exposure_in_report_ccy=0.0,  # optional
    units=0.0,  # optional
    counted=True,  # optional
    not_counted_by="...",  # optional — Available values: MeasureFilter, MissingData, OtherLeg.
    contribution=0.0,  # optional
    share_of_group=0.0,  # optional
    share_of_denominator=0.0,  # optional
    denominator_contribution=0.0,  # optional
    decisive=True,  # optional
    reason="..."  # optional
)
```

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


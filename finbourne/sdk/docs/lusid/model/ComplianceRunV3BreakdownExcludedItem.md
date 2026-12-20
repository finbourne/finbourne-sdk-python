# ComplianceRunV3BreakdownExcludedItem

An item a V3 compliance rule saw but left out before grouping.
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
| **excluded_by** | **str** | Optional | Available values: Filter, AdvancedFilter, NoGroupValue, MissingData. |
| **reason** | **str** | Optional | *No description available.* |
| **denominator_contribution** | **float** | Optional | *No description available.* |
| **advanced_filter_group** | [ComplianceRunV3BreakdownAdvancedFilterGroup](ComplianceRunV3BreakdownAdvancedFilterGroup.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3BreakdownExcludedItem import ComplianceRunV3BreakdownExcludedItem

instance = ComplianceRunV3BreakdownExcludedItem(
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
    excluded_by="...",  # optional — Available values: Filter, AdvancedFilter, NoGroupValue, MissingData.
    reason="...",  # optional
    denominator_contribution=0.0,  # optional
    advanced_filter_group=ComplianceRunV3BreakdownAdvancedFilterGroup(...)  # optional
)
```

- [ResourceId](ResourceId.md)
- [ComplianceRunV3BreakdownAdvancedFilterGroup](ComplianceRunV3BreakdownAdvancedFilterGroup.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


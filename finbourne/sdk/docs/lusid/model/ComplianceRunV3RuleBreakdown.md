# ComplianceRunV3RuleBreakdown

What one V3 compliance rule did for one portfolio in one run: every group it made with its figures and limits, every  item in each group and what it contributed, and every item it left out and why.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **run_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **rule_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **effective_at** | **datetime** | Optional | *No description available.* |
| **as_at** | **datetime** | Optional | *No description available.* |
| **schedule** | **str** | Optional | Available values: PreTrade, PostTrade. |
| **instigated_at** | **datetime** | Optional | *No description available.* |
| **completed_at** | **datetime** | Optional | *No description available.* |
| **subject** | **str** | Optional | Available values: Holdings, Orders. |
| **outcome** | **str** | Optional | Available values: Success, Warning, Failure, MissingData, Errored. |
| **description** | **str** | Optional | *No description available.* |
| **unit** | **str** | Optional | Available values: Absolute, Percentage. |
| **portfolio_denominator** | **float** | Optional | *No description available.* |
| **denominator_property** | **str** | Optional | *No description available.* |
| **denominator_description** | **str** | Optional | *No description available.* |
| **missing_data** | **List[str]** | Optional | *No description available.* |
| **affected_orders** | [List[ResourceId]](ResourceId.md) | Optional | *No description available.* |
| **report_currency** | **str** | Optional | *No description available.* |
| **groups** | [List[ComplianceRunV3BreakdownGroup]](ComplianceRunV3BreakdownGroup.md) | Optional | *No description available.* |
| **advanced_filter_groups** | [List[ComplianceRunV3BreakdownAdvancedFilterGroup]](ComplianceRunV3BreakdownAdvancedFilterGroup.md) | Optional | *No description available.* |
| **excluded_items** | [List[ComplianceRunV3BreakdownExcludedItem]](ComplianceRunV3BreakdownExcludedItem.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3RuleBreakdown import ComplianceRunV3RuleBreakdown

instance = ComplianceRunV3RuleBreakdown(
    run_id=ResourceId(...),  # optional
    portfolio_id=ResourceId(...),  # optional
    rule_id=ResourceId(...),  # optional
    effective_at=datetime.now(),  # optional
    as_at=datetime.now(),  # optional
    schedule="...",  # optional — Available values: PreTrade, PostTrade.
    instigated_at=datetime.now(),  # optional
    completed_at=datetime.now(),  # optional
    subject="...",  # optional — Available values: Holdings, Orders.
    outcome="...",  # optional — Available values: Success, Warning, Failure, MissingData, Errored.
    description="...",  # optional
    unit="...",  # optional — Available values: Absolute, Percentage.
    portfolio_denominator=0.0,  # optional
    denominator_property="...",  # optional
    denominator_description="...",  # optional
    missing_data=,  # optional
    affected_orders=[],  # optional
    report_currency="...",  # optional
    groups=[],  # optional
    advanced_filter_groups=[],  # optional
    excluded_items=[]  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ComplianceRunV3BreakdownGroup](ComplianceRunV3BreakdownGroup.md)
- [ComplianceRunV3BreakdownAdvancedFilterGroup](ComplianceRunV3BreakdownAdvancedFilterGroup.md)
- [ComplianceRunV3BreakdownExcludedItem](ComplianceRunV3BreakdownExcludedItem.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


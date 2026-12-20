# ComplianceBreachV3Response

A post-trade compliance breach as returned by the API: one episode of a V3 compliance rule breaching for one  portfolio and one group of the rule's grouping, from the instant it was first raised, with every run that has seen it, oldest first.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **rule_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **group** | **str** | Optional | *No description available.* |
| **type** | **str** | Optional | Available values: Warning, Failure. |
| **breached_limit_levels** | **List[str]** | Optional | *No description available.* |
| **status** | **str** | Optional | Available values: Open, Resolved, Closed. |
| **effective_at** | **datetime** | Optional | *No description available.* |
| **as_at** | **datetime** | Optional | *No description available.* |
| **runs** | [List[ComplianceBreachV3RunResponse]](ComplianceBreachV3RunResponse.md) | Optional | *No description available.* |
| **closed_at** | **datetime** | Optional | *No description available.* |
| **close_reason** | **str** | Optional | *No description available.* |
| **description** | **str** | Optional | *No description available.* |
| **workflow_task_definition_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **workflow_task_id** | **str** | Optional | *No description available.* |
| **properties** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | *No description available.* |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceBreachV3Response import ComplianceBreachV3Response

instance = ComplianceBreachV3Response(
    id=ResourceId(...),  # optional
    rule_id=ResourceId(...),  # optional
    portfolio_id=ResourceId(...),  # optional
    group="...",  # optional
    type="...",  # optional — Available values: Warning, Failure.
    breached_limit_levels=,  # optional
    status="...",  # optional — Available values: Open, Resolved, Closed.
    effective_at=datetime.now(),  # optional
    as_at=datetime.now(),  # optional
    runs=[],  # optional
    closed_at=datetime.now(),  # optional
    close_reason="...",  # optional
    description="...",  # optional
    workflow_task_definition_id=ResourceId(...),  # optional
    workflow_task_id="...",  # optional
    properties=PerpetualProperty(...),  # optional
    version=Version(...),  # optional
    links=[]  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ComplianceBreachV3RunResponse](ComplianceBreachV3RunResponse.md)
- [ResourceId](ResourceId.md)
- [PerpetualProperty](PerpetualProperty.md)
- [Version](Version.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


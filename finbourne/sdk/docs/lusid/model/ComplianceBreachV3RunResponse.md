# ComplianceBreachV3RunResponse

One compliance run that saw a breach: the run, the instant it evaluated at, and the result it had for the breach's  rule, portfolio and group.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **run_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **evaluated_at** | **datetime** | Optional | *No description available.* |
| **result** | **str** | Optional | Available values: Success, Warning, Failure. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceBreachV3RunResponse import ComplianceBreachV3RunResponse

instance = ComplianceBreachV3RunResponse(
    run_id=ResourceId(...),  # optional
    evaluated_at=datetime.now(),  # optional
    result="..."  # optional — Available values: Success, Warning, Failure.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


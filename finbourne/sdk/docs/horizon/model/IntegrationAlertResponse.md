# IntegrationAlertResponse

An alert raised by a monitoring rule on an integration instance, with the actions taken on it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | **int** | Required | *No description available.* |
| **instance_id** | **str** | Required | *No description available.* |
| **instance_name** | **str** | Required | *No description available.* |
| **integration_type** | **str** | Required | *No description available.* |
| **rule_type** | **str** | Required | *No description available.* |
| **severity** | **str** | Required | *No description available.* |
| **severity_level** | **int** | Required | *No description available.* |
| **state** | **str** | Required | *No description available.* |
| **alert_key** | **str** | Required | *No description available.* |
| **run_id** | **str** | Optional | *No description available.* |
| **first_detected_at** | **datetime** | Required | *No description available.* |
| **last_detected_at** | **datetime** | Required | *No description available.* |
| **details** | **Dict[str, str]** | Required | *No description available.* |
| **resolved_at** | **datetime** | Optional | *No description available.* |
| **resolution_reason** | **str** | Optional | *No description available.* |
| **acknowledgement** | [AlertActionResponse](AlertActionResponse.md) | Optional | *No description available.* |
| **snooze** | [AlertSnoozeResponse](AlertSnoozeResponse.md) | Optional | *No description available.* |
| **dismissal** | [AlertActionResponse](AlertActionResponse.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.IntegrationAlertResponse import IntegrationAlertResponse

instance = IntegrationAlertResponse(
    id=0,  # required
    instance_id="...",  # required
    instance_name="...",  # required
    integration_type="...",  # required
    rule_type="...",  # required
    severity="...",  # required
    severity_level=0,  # required
    state="...",  # required
    alert_key="...",  # required
    run_id="...",  # optional
    first_detected_at=datetime.now(),  # required
    last_detected_at=datetime.now(),  # required
    details=,  # required
    resolved_at=datetime.now(),  # optional
    resolution_reason="...",  # optional
    acknowledgement=AlertActionResponse(...),  # optional
    snooze=AlertSnoozeResponse(...),  # optional
    dismissal=AlertActionResponse(...)  # optional
)
```

- [AlertActionResponse](AlertActionResponse.md)
- [AlertSnoozeResponse](AlertSnoozeResponse.md)
- [AlertActionResponse](AlertActionResponse.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


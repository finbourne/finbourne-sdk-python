# RecRequiredApproval

An approval slot required for a result set, passed through from the rec definition's review configuration.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **approval_code** | **str** | Required | Client-defined identifier for the approval slot (e.g. &#39;Desk&#39;, &#39;Risk&#39;). |
| **description** | **str** | Optional | Human-readable label for the approval slot. |
| **current_user_can_decide** | **bool** | Optional | Whether the calling user can decide this approval slot, evaluated at request time. It is true if the user meets the decidingUser of the slot, nobody holds a standing decision on the slot, and the user holds no standing decision on another slot. It does not include the approval status, the instance status or the entitlement. The provideApprovalDecision capability of the result set reports those. Always false within previousRuns. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecRequiredApproval import RecRequiredApproval

instance = RecRequiredApproval(
    approval_code="...",  # required — Client-defined identifier for the approval slot (e.g. &#39;Desk&#39;, &#39;Risk&#39;).
    description="...",  # optional — Human-readable label for the approval slot.
    current_user_can_decide=True  # optional — Whether the calling user can decide this approval slot, evaluated at request time. It is true if the user meets the decidingUser of the slot, nobody holds a standing decision on the slot, and the user holds no standing decision on another slot. It does not include the approval status, the instance status or the entitlement. The provideApprovalDecision capability of the result set reports those. Always false within previousRuns.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


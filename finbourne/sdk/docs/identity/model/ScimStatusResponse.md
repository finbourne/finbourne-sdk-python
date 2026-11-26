# ScimStatusResponse

Whether SCIM provisioning is enabled for the domain. Never includes the token
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **enabled** | **bool** | Optional | Whether SCIM is enabled, i.e. at least one SCIM API token is still valid |
| **base_url** | **str** | Optional | The base URL to configure in the identity provider for SCIM. Null when SCIM is not enabled |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.ScimStatusResponse import ScimStatusResponse

instance = ScimStatusResponse(
    enabled=True,  # optional — Whether SCIM is enabled, i.e. at least one SCIM API token is still valid
    base_url="..."  # optional — The base URL to configure in the identity provider for SCIM. Null when SCIM is not enabled
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


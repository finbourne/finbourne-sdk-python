# Provisioning

How users signing in through the identity provider are provisioned
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **roles** | [ProvisioningRoles](ProvisioningRoles.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.Provisioning import Provisioning

instance = Provisioning(
    roles=ProvisioningRoles(...)  # required
)
```


## Related Models

- [ProvisioningRoles](ProvisioningRoles.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


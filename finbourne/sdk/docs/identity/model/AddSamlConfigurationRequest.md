# AddSamlConfigurationRequest

A request to create or update the SAML configuration of the domain
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **idp** | [IdentityProviderInfo](IdentityProviderInfo.md) | Required | *No description available.* |
| **provisioning** | [Provisioning](Provisioning.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.AddSamlConfigurationRequest import AddSamlConfigurationRequest

instance = AddSamlConfigurationRequest(
    idp=IdentityProviderInfo(...),  # required
    provisioning=Provisioning(...)  # required
)
```


## Related Models

- [IdentityProviderInfo](IdentityProviderInfo.md)
- [Provisioning](Provisioning.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


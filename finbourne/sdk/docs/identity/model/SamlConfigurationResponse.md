# SamlConfigurationResponse

The SAML configuration of the domain
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **idp** | [IdentityProviderInfoResponse](IdentityProviderInfoResponse.md) | Optional | *No description available.* |
| **lusid** | [CustomerSsoLinks](CustomerSsoLinks.md) | Optional | *No description available.* |
| **provisioning** | [Provisioning](Provisioning.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.SamlConfigurationResponse import SamlConfigurationResponse

instance = SamlConfigurationResponse(
    idp=IdentityProviderInfoResponse(...),  # optional
    lusid=CustomerSsoLinks(...),  # optional
    provisioning=Provisioning(...)  # optional
)
```


## Related Models

- [IdentityProviderInfoResponse](IdentityProviderInfoResponse.md)
- [CustomerSsoLinks](CustomerSsoLinks.md)
- [Provisioning](Provisioning.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


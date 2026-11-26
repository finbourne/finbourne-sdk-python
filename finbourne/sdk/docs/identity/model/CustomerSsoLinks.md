# CustomerSsoLinks

The details of LUSID as the service provider, to be entered into the identity provider to configure SAML
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **assertion_consumer_service_url** | **str** | Optional | The URL that the identity provider sends SAML responses to (also known as the reply URL) |
| **entity_id** | **str** | Optional | The Entity ID (also known as the audience) of LUSID as the service provider |
| **relay_state** | **str** | Optional | The default relay state to configure in the identity provider, so that users are sent to the domain after signing in |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.CustomerSsoLinks import CustomerSsoLinks

instance = CustomerSsoLinks(
    assertion_consumer_service_url="...",  # optional — The URL that the identity provider sends SAML responses to (also known as the reply URL)
    entity_id="...",  # optional — The Entity ID (also known as the audience) of LUSID as the service provider
    relay_state="..."  # optional — The default relay state to configure in the identity provider, so that users are sent to the domain after signing in
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# IdentityProviderInfo

The identity provider details to configure SAML
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **issuer** | **str** | Required | The issuer (also known as the Entity ID) of the identity provider |
| **login_url** | **str** | Required | The URL of the identity provider that users are sent to in order to sign in |
| **x509_certificate** | **str** | Optional | The X509 signing certificate of the identity provider, as a base64 encoded DER certificate. A PEM certificate or a base64 encoded PEM certificate is also accepted and is converted to a base64 encoded DER certificate. Required when SAML is first configured with the identity provider&#39;s own values. When updating, omit it (or leave it empty) to keep the current certificate, or provide a different certificate to rotate it. A different certificate is also required when the identity provider&#39;s own values replace placeholder values. Ignored with placeholder values, which are saved with a new certificate whose private key is discarded |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.IdentityProviderInfo import IdentityProviderInfo

instance = IdentityProviderInfo(
    issuer="...",  # required — The issuer (also known as the Entity ID) of the identity provider
    login_url="...",  # required — The URL of the identity provider that users are sent to in order to sign in
    x509_certificate="..."  # optional — The X509 signing certificate of the identity provider, as a base64 encoded DER certificate. A PEM certificate or a base64 encoded PEM certificate is also accepted and is converted to a base64 encoded DER certificate. Required when SAML is first configured with the identity provider&#39;s own values. When updating, omit it (or leave it empty) to keep the current certificate, or provide a different certificate to rotate it. A different certificate is also required when the identity provider&#39;s own values replace placeholder values. Ignored with placeholder values, which are saved with a new certificate whose private key is discarded
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# IdentityProviderInfoResponse

The identity provider details
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **issuer** | **str** | Optional | The issuer (also known as the Entity ID) of the identity provider |
| **login_url** | **str** | Optional | The URL of the identity provider that users are sent to in order to sign in |
| **x509_certificate** | **str** | Optional | The X509 signing certificate of the identity provider currently in use, as a base64 encoded DER certificate |
| **x509_certificate_expiry** | **datetime** | Optional | The expiry of the X509 certificate currently in use |
| **x509_certificate_thumbprint** | **str** | Optional | The base64url encoded SHA-256 thumbprint of the X509 certificate currently in use |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.IdentityProviderInfoResponse import IdentityProviderInfoResponse

instance = IdentityProviderInfoResponse(
    issuer="...",  # optional — The issuer (also known as the Entity ID) of the identity provider
    login_url="...",  # optional — The URL of the identity provider that users are sent to in order to sign in
    x509_certificate="...",  # optional — The X509 signing certificate of the identity provider currently in use, as a base64 encoded DER certificate
    x509_certificate_expiry=datetime.now(),  # optional — The expiry of the X509 certificate currently in use
    x509_certificate_thumbprint="..."  # optional — The base64url encoded SHA-256 thumbprint of the X509 certificate currently in use
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


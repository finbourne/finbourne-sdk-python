# identity.IdentityProviderApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**add_saml_configuration**](IdentityProviderApi.md#add_saml_configuration) | **PUT** /identity/api/identityprovider/saml | [EXPERIMENTAL] AddSamlConfiguration: Add SAML configuration
[**add_scim**](IdentityProviderApi.md#add_scim) | **PUT** /identity/api/identityprovider/scim | AddScim: Add SCIM
[**get_saml_configuration**](IdentityProviderApi.md#get_saml_configuration) | **GET** /identity/api/identityprovider/saml | [EXPERIMENTAL] GetSamlConfiguration: Get SAML configuration
[**get_scim**](IdentityProviderApi.md#get_scim) | **GET** /identity/api/identityprovider/scim | GetScim: Get SCIM status
[**remove_saml_configuration**](IdentityProviderApi.md#remove_saml_configuration) | **DELETE** /identity/api/identityprovider/saml | [EXPERIMENTAL] RemoveSamlConfiguration: Remove SAML configuration
[**remove_scim**](IdentityProviderApi.md#remove_scim) | **DELETE** /identity/api/identityprovider/scim | RemoveScim: Remove SCIM
[**start_saml_configuration**](IdentityProviderApi.md#start_saml_configuration) | **POST** /identity/api/identityprovider/saml/$start | [EXPERIMENTAL] StartSamlConfiguration: Start SAML configuration


### Example

```python
from finbourne.sdk.exceptions import ApiException
from finbourne.sdk.extensions.configuration_options import ConfigurationOptions
from finbourne.sdk.services.identity.models import *

from finbourne.sdk.extensions import (
  SyncApiClientFactory
)

from finbourne.sdk.services.identity.api.identity_provider_api import IdentityProviderApi

# opts = ConfigurationOptions()
# opts.total_timeout_ms = 30_000

# uncomment the below to use an api client factory with overrides
# api_client_factory = SyncApiClientFactory(opts=opts)

api_client_factory = SyncApiClientFactory()
api_instance = api_client_factory.build(IdentityProviderApi)
```

---

# **add_saml_configuration**
> SamlConfigurationResponse addSamlConfiguration = add_saml_configuration(add_saml_configuration_request=add_saml_configuration_request)

[EXPERIMENTAL] AddSamlConfiguration: Add SAML configuration

Creates or updates the SAML configuration. The X509 certificate is required when SAML is first configured with the identity provider's own values, and when they replace placeholder values (Connect), where it must be the identity provider's own certificate rather than the one saved with the placeholder values. When updating the identity provider's own values, omit the certificate to keep the current one, or provide a different certificate to rotate it. Placeholder values are always saved with a new certificate whose private key is discarded, and any certificate sent with them is ignored. The issuer and login URL must both be placeholder values or both be the identity provider's own values. The previous certificate is deleted once the new one is in use

### Example

```python
api_instance = api_client_factory.build(IdentityProviderApi)
add_saml_configuration_request = AddSamlConfigurationRequest()
api_response = api_instance.add_saml_configuration(add_saml_configuration_request=add_saml_configuration_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **add_saml_configuration_request** | [**AddSamlConfigurationRequest**](../model/AddSamlConfigurationRequest.md)| The SAML configuration | [optional] 

### Return type

[**SamlConfigurationResponse**](../model/SamlConfigurationResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created or updated SAML configuration |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **add_scim**
> AddScimResponse addScim = add_scim(api_token_action=api_token_action, old_api_token_deactivation=old_api_token_deactivation)

AddScim: Add SCIM

Generates an API token to be used for SCIM

### Example

```python
api_instance = api_client_factory.build(IdentityProviderApi)
api_token_action = 'api_token_action_example' # str (optional)
old_api_token_deactivation = '2013-10-20T19:20:30+01:00' # datetime (optional)
api_response = api_instance.add_scim(api_token_action=api_token_action, old_api_token_deactivation=old_api_token_deactivation)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_token_action** | **str**| The action to take. For the API token. Defaults to \&quot;ensure\&quot; | [optional] 
 **old_api_token_deactivation** | **datetime**| Optional deactivation date for the old API token. Only used if apiTokenAction is \&quot;regenerate\&quot; | [optional] 

### Return type

[**AddScimResponse**](../model/AddScimResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The base URL and API token to be used |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **get_saml_configuration**
> SamlConfigurationResponse getSamlConfiguration = get_saml_configuration()

[EXPERIMENTAL] GetSamlConfiguration: Get SAML configuration

Gets the SAML configuration of the domain, including the details of LUSID as the service provider to enter into the identity provider

### Example

```python
api_instance = api_client_factory.build(IdentityProviderApi)
api_response = api_instance.get_saml_configuration()
pprint(api_response)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**SamlConfigurationResponse**](../model/SamlConfigurationResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The SAML configuration |  -  |
**404** | No SAML configuration exists for the domain |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **get_scim**
> ScimStatusResponse getScim = get_scim()

GetScim: Get SCIM status

Gets whether SCIM is enabled for the domain. The API token itself is never returned

### Example

```python
api_instance = api_client_factory.build(IdentityProviderApi)
api_response = api_instance.get_scim()
pprint(api_response)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ScimStatusResponse**](../model/ScimStatusResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The SCIM status |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **remove_saml_configuration**
> removeSamlConfiguration = remove_saml_configuration()

[EXPERIMENTAL] RemoveSamlConfiguration: Remove SAML configuration

Removes the SAML configuration and deletes its X509 certificate

### Example

```python
api_instance = api_client_factory.build(IdentityProviderApi)
api_instance.remove_saml_configuration()
```

### Parameters
This endpoint does not need any parameter.

### Return type

void (empty response body)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | No SAML configuration exists for the domain |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **remove_scim**
> removeScim = remove_scim()

RemoveScim: Remove SCIM

Deactivates any existing SCIM API token

### Example

```python
api_instance = api_client_factory.build(IdentityProviderApi)
api_instance.remove_scim()
```

### Parameters
This endpoint does not need any parameter.

### Return type

void (empty response body)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **start_saml_configuration**
> CustomerSsoLinks startSamlConfiguration = start_saml_configuration()

[EXPERIMENTAL] StartSamlConfiguration: Start SAML configuration

Starts the SAML configuration with placeholder values, so that the details of LUSID as the service provider can be entered into the identity provider before its own values are known. The placeholder values are saved with a new certificate whose private key is discarded. If placeholder values are already saved, they are saved again with a new certificate, keeping the reply address, audience and role rule, and the previous certificate is deleted. A new configuration takes its roles from the fbn-groups SAML attribute until it is connected. Fails if the identity provider's own values are already saved. Returns only the details of LUSID to enter into the identity provider; the whole SAML configuration is returned by Get SAML configuration

### Example

```python
api_instance = api_client_factory.build(IdentityProviderApi)
api_response = api_instance.start_saml_configuration()
pprint(api_response)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**CustomerSsoLinks**](../model/CustomerSsoLinks.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The details of LUSID to enter into the identity provider |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


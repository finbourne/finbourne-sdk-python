# identity.CellManagementApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**accept_cell_attachment**](CellManagementApi.md#accept_cell_attachment) | **POST** /identity/api/cellmanagement/acceptattachment | [EARLY ACCESS] AcceptCellAttachment: Accept (or retry) a cell attachment
[**detach_parent_cell**](CellManagementApi.md#detach_parent_cell) | **PUT** /identity/api/cellmanagement/detach | [EARLY ACCESS] DetachParentCell: Detach this cell from its parent
[**get_cell_parent_status**](CellManagementApi.md#get_cell_parent_status) | **GET** /identity/api/cellmanagement/parentcell | [EARLY ACCESS] GetCellParentStatus: Get cell parent status
[**refuse_cell_attachment**](CellManagementApi.md#refuse_cell_attachment) | **POST** /identity/api/cellmanagement/refuseattachment | [EARLY ACCESS] RefuseCellAttachment: Refuse a Proposed cell attachment
[**remove_primary_domain**](CellManagementApi.md#remove_primary_domain) | **DELETE** /identity/api/cellmanagement/primarydomain | [EARLY ACCESS] RemovePrimaryDomain: Remove primary domain
[**rotate_attaching_key**](CellManagementApi.md#rotate_attaching_key) | **PUT** /identity/api/cellmanagement/attachingkey/rotate | [EARLY ACCESS] RotateAttachingKey: Rotate the stored Attaching Key on an Attached cell
[**rotate_domain_keys**](CellManagementApi.md#rotate_domain_keys) | **POST** /identity/api/cellmanagement/rotatedomainkeys | [EARLY ACCESS] RotateDomainKeys: Rotate the keys this cell&#39;s domains use with the parent admin portal
[**set_attaching_key**](CellManagementApi.md#set_attaching_key) | **PUT** /identity/api/cellmanagement/attachingkey | [EARLY ACCESS] SetAttachingKey: Store the Attaching Key pasted from the parent admin portal
[**set_parent_cell**](CellManagementApi.md#set_parent_cell) | **PUT** /identity/api/cellmanagement/parentcell | [EARLY ACCESS] SetParentCell: Set parent cell
[**set_primary_domain**](CellManagementApi.md#set_primary_domain) | **PUT** /identity/api/cellmanagement/primarydomain | [EARLY ACCESS] SetPrimaryDomain: Set primary domain


### Example

```python
from finbourne.sdk.exceptions import ApiException
from finbourne.sdk.extensions.configuration_options import ConfigurationOptions
from finbourne.sdk.services.identity.models import *

from finbourne.sdk.extensions import (
  SyncApiClientFactory
)

from finbourne.sdk.services.identity.api.cell_management_api import CellManagementApi

# opts = ConfigurationOptions()
# opts.total_timeout_ms = 30_000

# uncomment the below to use an api client factory with overrides
# api_client_factory = SyncApiClientFactory(opts=opts)

api_client_factory = SyncApiClientFactory()
api_instance = api_client_factory.build(CellManagementApi)
```

---

# **accept_cell_attachment**
> CellParentStatusResponse acceptCellAttachment = accept_cell_attachment()

[EARLY ACCESS] AcceptCellAttachment: Accept (or retry) a cell attachment

Confirms a Proposed attachment, or retries one that previously failed, and registers the cell with the parent admin domain. The cell must be `Proposed` (with an Attaching Key already set through `SetAttachingKey`) or `Failed`. A retry resumes from the last completed registration step, so it is safe to call repeatedly after a failure. To abandon a failed attempt instead, call `DetachParentCell`. Only the designated primary domain may call this. Requires JWT authentication.

### Example

```python
api_instance = api_client_factory.build(CellManagementApi)
api_response = api_instance.accept_cell_attachment()
pprint(api_response)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated cell parent status |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **detach_parent_cell**
> CellParentStatusResponse detachParentCell = detach_parent_cell(detach_parent_cell_request)

[EARLY ACCESS] DetachParentCell: Detach this cell from its parent

Double-invoke pattern. The first call with `Confirm=false` moves the cell to Detaching; the second call with `Confirm=true` detaches it: the parent admin domain's access to this cell is revoked, the stored Attaching Key is deleted, and the parent admin domain is notified where possible. The cell must be `Attached`, `Attaching`, `Failed` or `Detaching`. To retry a Failed attachment instead of abandoning it, call `AcceptCellAttachment`. Only the designated primary domain may call this. Requires JWT authentication.

### Example

```python
api_instance = api_client_factory.build(CellManagementApi)
detach_parent_cell_request = DetachParentCellRequest()
api_response = api_instance.detach_parent_cell(detach_parent_cell_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **detach_parent_cell_request** | [**DetachParentCellRequest**](../model/DetachParentCellRequest.md)|  | [required] 

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated cell parent status |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **get_cell_parent_status**
> CellParentStatusResponse getCellParentStatus = get_cell_parent_status()

[EARLY ACCESS] GetCellParentStatus: Get cell parent status

Returns the current cell parent relationship status including primary domain, admin domain name, and attachment status.

### Example

```python
api_instance = api_client_factory.build(CellManagementApi)
api_response = api_instance.get_cell_parent_status()
pprint(api_response)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The cell parent status |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **refuse_cell_attachment**
> CellParentStatusResponse refuseCellAttachment = refuse_cell_attachment()

[EARLY ACCESS] RefuseCellAttachment: Refuse a Proposed cell attachment

Rejects a Proposed attachment, deletes the stored Attaching Key, and returns the cell to Standalone. Only the designated primary domain may call this. Requires JWT authentication.

### Example

```python
api_instance = api_client_factory.build(CellManagementApi)
api_response = api_instance.refuse_cell_attachment()
pprint(api_response)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated cell parent status |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **remove_primary_domain**
> CellParentStatusResponse removePrimaryDomain = remove_primary_domain()

[EARLY ACCESS] RemovePrimaryDomain: Remove primary domain

Removes the primary domain designation for this cell. Only the current primary domain or FINBOURNE staff can perform this. Requires JWT authentication (PAT tokens are rejected).

### Example

```python
api_instance = api_client_factory.build(CellManagementApi)
api_response = api_instance.remove_primary_domain()
pprint(api_response)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated cell parent status |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **rotate_attaching_key**
> CellParentStatusResponse rotateAttachingKey = rotate_attaching_key(rotate_attaching_key_request)

[EARLY ACCESS] RotateAttachingKey: Rotate the stored Attaching Key on an Attached cell

Replaces the stored Attaching Key with a new one issued by the parent admin portal, for example after the key has been refreshed there. The cell's attachment status and parent admin domain are unchanged. The cell must currently be `Attached`. Only the designated primary domain may call this. Requires JWT authentication (PAT tokens are rejected).

### Example

```python
api_instance = api_client_factory.build(CellManagementApi)
rotate_attaching_key_request = RotateAttachingKeyRequest()
api_response = api_instance.rotate_attaching_key(rotate_attaching_key_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rotate_attaching_key_request** | [**RotateAttachingKeyRequest**](../model/RotateAttachingKeyRequest.md)|  | [required] 

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated cell parent status |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **rotate_domain_keys**
> CellParentStatusResponse rotateDomainKeys = rotate_domain_keys()

[EARLY ACCESS] RotateDomainKeys: Rotate the keys this cell's domains use with the parent admin portal

Schedules every key that this cell's domains use to authenticate with the parent admin portal for replacement, whatever its expiry date. Replacement happens asynchronously, within about an hour of the call, and each new key is sent to the parent admin portal. Use this when a key may have been compromised, or when the parent admin portal no longer holds a domain's current key. The cell must currently be `Attached`. Only the designated primary domain may call this. Requires JWT authentication (PAT tokens are rejected).

### Example

```python
api_instance = api_client_factory.build(CellManagementApi)
api_response = api_instance.rotate_domain_keys()
pprint(api_response)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The cell parent status |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **set_attaching_key**
> CellParentStatusResponse setAttachingKey = set_attaching_key(set_attaching_key_request)

[EARLY ACCESS] SetAttachingKey: Store the Attaching Key pasted from the parent admin portal

Stores the Attaching Key issued by the parent admin portal and records a Proposed attachment to the given parent admin domain. Only the designated primary domain may call this. Requires JWT authentication (PAT tokens are rejected).

### Example

```python
api_instance = api_client_factory.build(CellManagementApi)
set_attaching_key_request = SetAttachingKeyRequest()
api_response = api_instance.set_attaching_key(set_attaching_key_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set_attaching_key_request** | [**SetAttachingKeyRequest**](../model/SetAttachingKeyRequest.md)|  | [required] 

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated cell parent status |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **set_parent_cell**
> CellParentStatusResponse setParentCell = set_parent_cell(set_parent_cell_request)

[EARLY ACCESS] SetParentCell: Set parent cell

Sets the parent cell for this cell. Uses a double-invoke pattern: first call (confirm=false) sets status to Proposed, second call (confirm=true) transitions to Attaching. Only the designated primary domain can call this. Requires JWT authentication (PAT tokens are rejected).

### Example

```python
api_instance = api_client_factory.build(CellManagementApi)
set_parent_cell_request = SetParentCellRequest()
api_response = api_instance.set_parent_cell(set_parent_cell_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set_parent_cell_request** | [**SetParentCellRequest**](../model/SetParentCellRequest.md)|  | [required] 

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated cell parent status |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **set_primary_domain**
> CellParentStatusResponse setPrimaryDomain = set_primary_domain()

[EARLY ACCESS] SetPrimaryDomain: Set primary domain

Designates the calling domain as the primary domain for this cell. Requires JWT authentication (PAT tokens are rejected).

### Example

```python
api_instance = api_client_factory.build(CellManagementApi)
api_response = api_instance.set_primary_domain()
pprint(api_response)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**CellParentStatusResponse**](../model/CellParentStatusResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated cell parent status |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


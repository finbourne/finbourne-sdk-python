# lusid.DeemedDisposalDefinitionsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_deemed_disposal_definition**](DeemedDisposalDefinitionsApi.md#create_deemed_disposal_definition) | **POST** /api/api/deemeddisposaldefinitions/{scope} | [EXPERIMENTAL] CreateDeemedDisposalDefinition: Create a Deemed Disposal Definition.
[**delete_deemed_disposal_definition**](DeemedDisposalDefinitionsApi.md#delete_deemed_disposal_definition) | **DELETE** /api/api/deemeddisposaldefinitions/{scope}/{code} | [EXPERIMENTAL] DeleteDeemedDisposalDefinition: Delete a Deemed Disposal Definition.
[**get_deemed_disposal_definition**](DeemedDisposalDefinitionsApi.md#get_deemed_disposal_definition) | **GET** /api/api/deemeddisposaldefinitions/{scope}/{code} | [EXPERIMENTAL] GetDeemedDisposalDefinition: Get a Deemed Disposal Definition.
[**list_deemed_disposal_definitions**](DeemedDisposalDefinitionsApi.md#list_deemed_disposal_definitions) | **GET** /api/api/deemeddisposaldefinitions | [EXPERIMENTAL] ListDeemedDisposalDefinitions: List Deemed Disposal Definitions.
[**update_deemed_disposal_definition**](DeemedDisposalDefinitionsApi.md#update_deemed_disposal_definition) | **PUT** /api/api/deemeddisposaldefinitions/{scope}/{code} | [EXPERIMENTAL] UpdateDeemedDisposalDefinition: Update a Deemed Disposal Definition.


### Example

```python
from finbourne.sdk.exceptions import ApiException
from finbourne.sdk.extensions.configuration_options import ConfigurationOptions
from finbourne.sdk.services.lusid.models import *

from finbourne.sdk.extensions import (
  SyncApiClientFactory
)

from finbourne.sdk.services.lusid.api.deemed_disposal_definitions_api import DeemedDisposalDefinitionsApi

# opts = ConfigurationOptions()
# opts.total_timeout_ms = 30_000

# uncomment the below to use an api client factory with overrides
# api_client_factory = SyncApiClientFactory(opts=opts)

api_client_factory = SyncApiClientFactory()
api_instance = api_client_factory.build(DeemedDisposalDefinitionsApi)
```

---

# **create_deemed_disposal_definition**
> DeemedDisposalDefinition createDeemedDisposalDefinition = create_deemed_disposal_definition(scope, deemed_disposal_definition_request)

[EXPERIMENTAL] CreateDeemedDisposalDefinition: Create a Deemed Disposal Definition.

Create a Deemed Disposal Definition whose filter selects the holdings a valuation point deems disposed of  and re-acquired at market value. The filter must be a valid holdings filter.

### Example

```python
api_instance = api_client_factory.build(DeemedDisposalDefinitionsApi)
scope = 'scope_example' # str
deemed_disposal_definition_request = DeemedDisposalDefinitionRequest()
api_response = api_instance.create_deemed_disposal_definition(scope, deemed_disposal_definition_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Deemed Disposal Definition. | [required] 
 **deemed_disposal_definition_request** | [**DeemedDisposalDefinitionRequest**](../model/DeemedDisposalDefinitionRequest.md)| The contents of the Deemed Disposal Definition. | [required] 

### Return type

[**DeemedDisposalDefinition**](../model/DeemedDisposalDefinition.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The newly created Deemed Disposal Definition. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **delete_deemed_disposal_definition**
> DeletedEntityResponse deleteDeemedDisposalDefinition = delete_deemed_disposal_definition(scope, code)

[EXPERIMENTAL] DeleteDeemedDisposalDefinition: Delete a Deemed Disposal Definition.

Delete the given Deemed Disposal Definition. A definition that is applied by a valuation point cannot be deleted.

### Example

```python
api_instance = api_client_factory.build(DeemedDisposalDefinitionsApi)
scope = 'scope_example' # str
code = 'code_example' # str
api_response = api_instance.delete_deemed_disposal_definition(scope, code)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Deemed Disposal Definition to be deleted. | [required] 
 **code** | **str**| The code of the Deemed Disposal Definition to be deleted. Together with the scope this uniquely identifies the Deemed Disposal Definition. | [required] 

### Return type

[**DeletedEntityResponse**](../model/DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The datetime that the Deemed Disposal Definition was deleted. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **get_deemed_disposal_definition**
> DeemedDisposalDefinition getDeemedDisposalDefinition = get_deemed_disposal_definition(scope, code, as_at=as_at)

[EXPERIMENTAL] GetDeemedDisposalDefinition: Get a Deemed Disposal Definition.

Retrieve the definition of a particular Deemed Disposal Definition.

### Example

```python
api_instance = api_client_factory.build(DeemedDisposalDefinitionsApi)
scope = 'scope_example' # str
code = 'code_example' # str
as_at = '2013-10-20T19:20:30+01:00' # datetime (optional)
api_response = api_instance.get_deemed_disposal_definition(scope, code, as_at=as_at)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Deemed Disposal Definition. | [required] 
 **code** | **str**| The code of the Deemed Disposal Definition. Together with the scope this uniquely identifies the Deemed Disposal Definition. | [required] 
 **as_at** | **datetime**| The asAt datetime at which to retrieve the Deemed Disposal Definition. Defaults to returning the latest version if not specified. | [optional] 

### Return type

[**DeemedDisposalDefinition**](../model/DeemedDisposalDefinition.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Deemed Disposal Definition. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **list_deemed_disposal_definitions**
> PagedResourceListOfDeemedDisposalDefinition listDeemedDisposalDefinitions = list_deemed_disposal_definitions(as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by)

[EXPERIMENTAL] ListDeemedDisposalDefinitions: List Deemed Disposal Definitions.

List all the Deemed Disposal Definitions matching particular criteria.

### Example

```python
api_instance = api_client_factory.build(DeemedDisposalDefinitionsApi)
as_at = '2013-10-20T19:20:30+01:00' # datetime (optional)
page = 'page_example' # str (optional)
limit = 56 # int (optional)
filter = 'filter_example' # str (optional)
sort_by = ['sort_by_example'] # List[str] (optional)
api_response = api_instance.list_deemed_disposal_definitions(as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **as_at** | **datetime**| The asAt datetime at which to list the Deemed Disposal Definitions. Defaults to returning the latest version of each if not specified. | [optional] 
 **page** | **str**| The pagination token to use to continue listing Deemed Disposal Definitions; this              value is returned from the previous call. If a pagination token is provided, the filter and asAt fields              must not have changed since the original request. | [optional] 
 **limit** | **int**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] 
 **filter** | **str**| Expression to filter the results.              For example, to filter on the code, specify \&quot;id.Code eq &#39;Definition1&#39;\&quot;. For more information about filtering              results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] 
 **sort_by** | [**List[str]**](../model/str.md)| A list of field names to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] 

### Return type

[**PagedResourceListOfDeemedDisposalDefinition**](../model/PagedResourceListOfDeemedDisposalDefinition.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Deemed Disposal Definitions. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **update_deemed_disposal_definition**
> DeemedDisposalDefinition updateDeemedDisposalDefinition = update_deemed_disposal_definition(scope, code, update_deemed_disposal_definition_request)

[EXPERIMENTAL] UpdateDeemedDisposalDefinition: Update a Deemed Disposal Definition.

Replace the display name, description and filter of an existing Deemed Disposal Definition, creating a new  version. The filter must be a valid holdings filter.

### Example

```python
api_instance = api_client_factory.build(DeemedDisposalDefinitionsApi)
scope = 'scope_example' # str
code = 'code_example' # str
update_deemed_disposal_definition_request = UpdateDeemedDisposalDefinitionRequest()
api_response = api_instance.update_deemed_disposal_definition(scope, code, update_deemed_disposal_definition_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Deemed Disposal Definition. | [required] 
 **code** | **str**| The code of the Deemed Disposal Definition. Together with the scope this uniquely identifies the Deemed Disposal Definition. | [required] 
 **update_deemed_disposal_definition_request** | [**UpdateDeemedDisposalDefinitionRequest**](../model/UpdateDeemedDisposalDefinitionRequest.md)| The new contents of the Deemed Disposal Definition. | [required] 

### Return type

[**DeemedDisposalDefinition**](../model/DeemedDisposalDefinition.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated Deemed Disposal Definition. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


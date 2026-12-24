# lusid.TaxpayerScopesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_taxpayer_scope**](TaxpayerScopesApi.md#delete_taxpayer_scope) | **DELETE** /api/api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope.
[**get_taxpayer_scope**](TaxpayerScopesApi.md#get_taxpayer_scope) | **GET** /api/api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope.
[**list_taxpayer_scopes**](TaxpayerScopesApi.md#list_taxpayer_scopes) | **GET** /api/api/taxpayerscopes | [EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes.
[**upsert_taxpayer_scope**](TaxpayerScopesApi.md#upsert_taxpayer_scope) | **PUT** /api/api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope.


### Example

```python
from finbourne.sdk.exceptions import ApiException
from finbourne.sdk.extensions.configuration_options import ConfigurationOptions
from finbourne.sdk.services.lusid.models import *

from finbourne.sdk.extensions import (
  SyncApiClientFactory
)

from finbourne.sdk.services.lusid.api.taxpayer_scopes_api import TaxpayerScopesApi

# opts = ConfigurationOptions()
# opts.total_timeout_ms = 30_000

# uncomment the below to use an api client factory with overrides
# api_client_factory = SyncApiClientFactory(opts=opts)

api_client_factory = SyncApiClientFactory()
api_instance = api_client_factory.build(TaxpayerScopesApi)
```

---

# **delete_taxpayer_scope**
> DeletedEntityResponse deleteTaxpayerScope = delete_taxpayer_scope(scope, code, effective_at=effective_at)

[EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope.

Delete a Taxpayer Scope from the given effective datetime. It remains retrievable at earlier effective datetimes.

### Example

```python
api_instance = api_client_factory.build(TaxpayerScopesApi)
scope = 'scope_example' # str
code = 'code_example' # str
effective_at = 'effective_at_example' # str (optional)
api_response = api_instance.delete_taxpayer_scope(scope, code, effective_at=effective_at)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Taxpayer Scope to be deleted. | [required] 
 **code** | **str**| The code of the Taxpayer Scope to be deleted. Together with the scope this uniquely identifies the Taxpayer Scope. | [required] 
 **effective_at** | **str**| The effective datetime or cut label from which the Taxpayer Scope is deleted. Defaults to the current LUSID system datetime if not specified. | [optional] 

### Return type

[**DeletedEntityResponse**](../model/DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The datetime that the Taxpayer Scope was deleted. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **get_taxpayer_scope**
> TaxpayerScope getTaxpayerScope = get_taxpayer_scope(scope, code, effective_at=effective_at, as_at=as_at)

[EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope.

Retrieve a particular Taxpayer Scope, with the options in force at an effective and asAt datetime.

### Example

```python
api_instance = api_client_factory.build(TaxpayerScopesApi)
scope = 'scope_example' # str
code = 'code_example' # str
effective_at = 'effective_at_example' # str (optional)
as_at = '2013-10-20T19:20:30+01:00' # datetime (optional)
api_response = api_instance.get_taxpayer_scope(scope, code, effective_at=effective_at, as_at=as_at)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Taxpayer Scope. | [required] 
 **code** | **str**| The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope. | [required] 
 **effective_at** | **str**| The effective datetime or cut label at which to retrieve the Taxpayer Scope. Defaults to the current LUSID system datetime if not specified. | [optional] 
 **as_at** | **datetime**| The asAt datetime at which to retrieve the Taxpayer Scope. Defaults to returning the latest version if not specified. | [optional] 

### Return type

[**TaxpayerScope**](../model/TaxpayerScope.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Taxpayer Scope. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **list_taxpayer_scopes**
> PagedResourceListOfTaxpayerScope listTaxpayerScopes = list_taxpayer_scopes(effective_at=effective_at, as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by)

[EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes.

List all the Taxpayer Scopes matching the given criteria.

### Example

```python
api_instance = api_client_factory.build(TaxpayerScopesApi)
effective_at = 'effective_at_example' # str (optional)
as_at = '2013-10-20T19:20:30+01:00' # datetime (optional)
page = 'page_example' # str (optional)
limit = 56 # int (optional)
filter = 'filter_example' # str (optional)
sort_by = ['sort_by_example'] # List[str] (optional)
api_response = api_instance.list_taxpayer_scopes(effective_at=effective_at, as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **effective_at** | **str**| The effective datetime or cut label at which to list the Taxpayer Scopes. Defaults to the current LUSID system datetime if not specified. | [optional] 
 **as_at** | **datetime**| The asAt datetime at which to list Taxpayer Scopes. Defaults to returning the latest version of each Taxpayer Scope if not specified. | [optional] 
 **page** | **str**| The pagination token to use to continue listing Taxpayer Scopes; this value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt and asAt fields must not have changed since the original request. | [optional] 
 **limit** | **int**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] 
 **filter** | **str**| Expression to filter the results. The filterable fields are Id.Scope, Id.Code, DisplayName, Description, EquivalenceGroupDatasetId.Scope, EquivalenceGroupDatasetId.Code and Version. For example, to filter on the display name, specify \&quot;DisplayName startswith &#39;Example&#39;\&quot;. For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] 
 **sort_by** | [**List[str]**](../model/str.md)| A list of field names to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] 

### Return type

[**PagedResourceListOfTaxpayerScope**](../model/PagedResourceListOfTaxpayerScope.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Taxpayer Scopes. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **upsert_taxpayer_scope**
> TaxpayerScope upsertTaxpayerScope = upsert_taxpayer_scope(scope, code, upsert_taxpayer_scope_request)

[EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope.

Create a Taxpayer Scope, or replace all of its options from an effective datetime. A change becomes a new  bitemporal version: the options in force at earlier effective datetimes, and as of earlier asAt datetimes,  remain retrievable. An option that the request leaves out takes its default, and not the value it had before.

### Example

```python
api_instance = api_client_factory.build(TaxpayerScopesApi)
scope = 'scope_example' # str
code = 'code_example' # str
upsert_taxpayer_scope_request = UpsertTaxpayerScopeRequest()
api_response = api_instance.upsert_taxpayer_scope(scope, code, upsert_taxpayer_scope_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Taxpayer Scope. | [required] 
 **code** | **str**| The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope. | [required] 
 **upsert_taxpayer_scope_request** | [**UpsertTaxpayerScopeRequest**](../model/UpsertTaxpayerScopeRequest.md)| The options of the Taxpayer Scope from the effective datetime in the request, or the current LUSID system datetime if not specified. | [required] 

### Return type

[**TaxpayerScope**](../model/TaxpayerScope.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The Taxpayer Scope as it stands from the effective datetime. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


# lusid.TimelinesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**batch_create_closed_period_candidates**](TimelinesApi.md#batch_create_closed_period_candidates) | **POST** /api/api/timelines/{scope}/{code}/closedperiods/candidate/$batchCreate | [EXPERIMENTAL] BatchCreateClosedPeriodCandidates: Atomically create an ordered series of confirmed closed period candidates against a timeline entity
[**batch_create_closed_periods**](TimelinesApi.md#batch_create_closed_periods) | **POST** /api/api/timelines/{scope}/{code}/closedperiods/$batchCreate | [EXPERIMENTAL] BatchCreateClosedPeriods: Atomically create an ordered series of confirmed closed periods against a timeline entity
[**confirm_closed_period**](TimelinesApi.md#confirm_closed_period) | **POST** /api/api/timelines/{scope}/{code}/closedperiods/{closedPeriodId}/$confirm | [EXPERIMENTAL] ConfirmClosedPeriod: Confirm a Closed Period against a Timeline Entity
[**create_closed_period**](TimelinesApi.md#create_closed_period) | **POST** /api/api/timelines/{scope}/{code}/closedperiods | [EXPERIMENTAL] CreateClosedPeriod: Create a new closed period against a timeline entity
[**create_closed_period_candidate**](TimelinesApi.md#create_closed_period_candidate) | **POST** /api/api/timelines/{scope}/{code}/closedperiods/candidate | [EXPERIMENTAL] CreateClosedPeriodCandidate: Create a new closed period candidate against a timeline entity
[**create_timeline**](TimelinesApi.md#create_timeline) | **POST** /api/api/timelines | [EXPERIMENTAL] CreateTimeline: Create a Timeline
[**delete_timeline**](TimelinesApi.md#delete_timeline) | **DELETE** /api/api/timelines/{scope}/{code} | [EXPERIMENTAL] DeleteTimeline: Deletes a particular Timeline
[**get_closed_period**](TimelinesApi.md#get_closed_period) | **GET** /api/api/timelines/{scope}/{code}/closedperiods/{closedPeriodId} | [EXPERIMENTAL] GetClosedPeriod: Gets a Closed Period entity.
[**get_closed_period_history**](TimelinesApi.md#get_closed_period_history) | **GET** /api/api/timelines/{scope}/{code}/closedperiods/{closedPeriodId}/$history | [EXPERIMENTAL] GetClosedPeriodHistory: [EXPERIMENTAL] List the versions of a Closed Period
[**get_timeline**](TimelinesApi.md#get_timeline) | **GET** /api/api/timelines/{scope}/{code} | [EXPERIMENTAL] GetTimeline: Get a single Timeline by scope and code.
[**list_closed_periods**](TimelinesApi.md#list_closed_periods) | **GET** /api/api/timelines/{scope}/{code}/closedperiods | [EXPERIMENTAL] ListClosedPeriods: List ClosedPeriods for a specified Timeline.
[**list_timelines**](TimelinesApi.md#list_timelines) | **GET** /api/api/timelines | [EXPERIMENTAL] ListTimelines: List Timelines
[**reclose_closed_period**](TimelinesApi.md#reclose_closed_period) | **POST** /api/api/timelines/{scope}/{code}/closedperiods/{closedPeriodId}/$reclose | [EXPERIMENTAL] RecloseClosedPeriod: [EXPERIMENTAL] Re-close a Closed Period at later cut-offs
[**set_post_close_activity**](TimelinesApi.md#set_post_close_activity) | **POST** /api/api/timelines/{scope}/{code}/closedperiods/{closedPeriodId}/postcloseactivity | [EXPERIMENTAL] SetPostCloseActivity: Sets post-close activities to a Closed Period.
[**unconfirm_closed_period**](TimelinesApi.md#unconfirm_closed_period) | **POST** /api/api/timelines/{scope}/{code}/closedperiods/{closedPeriodId}/$unconfirm | [EXPERIMENTAL] UnconfirmClosedPeriod: Unconfirm a confirmed Closed Period against a Timeline Entity
[**update_timeline**](TimelinesApi.md#update_timeline) | **PUT** /api/api/timelines/{scope}/{code} | [EXPERIMENTAL] UpdateTimeline: Update Timeline defined by scope and code


### Example

```python
from finbourne.sdk.exceptions import ApiException
from finbourne.sdk.extensions.configuration_options import ConfigurationOptions
from finbourne.sdk.services.lusid.models import *

from finbourne.sdk.extensions import (
  SyncApiClientFactory
)

from finbourne.sdk.services.lusid.api.timelines_api import TimelinesApi

# opts = ConfigurationOptions()
# opts.total_timeout_ms = 30_000

# uncomment the below to use an api client factory with overrides
# api_client_factory = SyncApiClientFactory(opts=opts)

api_client_factory = SyncApiClientFactory()
api_instance = api_client_factory.build(TimelinesApi)
```

---

# **batch_create_closed_period_candidates**
> ResourceListOfClosedPeriod batchCreateClosedPeriodCandidates = batch_create_closed_period_candidates(scope, code, batch_create_closed_periods_request=batch_create_closed_periods_request)

[EXPERIMENTAL] BatchCreateClosedPeriodCandidates: Atomically create an ordered series of confirmed closed period candidates against a timeline entity

Creates an ordered series of closed period candidates against a timeline entity in a single transaction.  AsAtClosed is required on every item; unlike the single closed period endpoints it is not defaulted.  Any failure rolls back the whole batch - either every closed period is created, or none are.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
batch_create_closed_periods_request = BatchCreateClosedPeriodsRequest()
api_response = api_instance.batch_create_closed_period_candidates(scope, code, batch_create_closed_periods_request=batch_create_closed_periods_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the scope this uniquely identifies the Timeline. | [required] 
 **batch_create_closed_periods_request** | [**BatchCreateClosedPeriodsRequest**](../model/BatchCreateClosedPeriodsRequest.md)| The ordered set of Closed Periods to create | [optional] 

### Return type

[**ResourceListOfClosedPeriod**](../model/ResourceListOfClosedPeriod.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created closed periods |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **batch_create_closed_periods**
> ResourceListOfClosedPeriod batchCreateClosedPeriods = batch_create_closed_periods(scope, code, batch_create_closed_periods_request=batch_create_closed_periods_request)

[EXPERIMENTAL] BatchCreateClosedPeriods: Atomically create an ordered series of confirmed closed periods against a timeline entity

Creates an ordered series of confirmed closed periods against a timeline entity in a single transaction.  Each closed period's EffectiveStart is derived from the previous closed period's EffectiveEnd (or the  current chain tail for the first item), so EffectiveEnd must be strictly increasing across the batch.  AsAtClosed is required on every item and must be strictly increasing across the batch too; unlike the  single closed period endpoints it is not defaulted, since defaulting it per item would leave the  batch's AsAtClosed ordering to the wall clock rather than to the request.  Any failure rolls back the whole batch - either every closed period is created, or none are.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
batch_create_closed_periods_request = BatchCreateClosedPeriodsRequest()
api_response = api_instance.batch_create_closed_periods(scope, code, batch_create_closed_periods_request=batch_create_closed_periods_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the domain and scope this uniquely identifies the Timeline. | [required] 
 **batch_create_closed_periods_request** | [**BatchCreateClosedPeriodsRequest**](../model/BatchCreateClosedPeriodsRequest.md)| The ordered set of Closed Periods to create | [optional] 

### Return type

[**ResourceListOfClosedPeriod**](../model/ResourceListOfClosedPeriod.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created closed periods |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **confirm_closed_period**
> ClosedPeriod confirmClosedPeriod = confirm_closed_period(scope, code, closed_period_id, body=body)

[EXPERIMENTAL] ConfirmClosedPeriod: Confirm a Closed Period against a Timeline Entity

Confirms a Closed Period against a Timeline Entity. Deletes any other unconfirmed Closed Periods on the Timeline.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
closed_period_id = 'closed_period_id_example' # str
body = {} # object (optional)
api_response = api_instance.confirm_closed_period(scope, code, closed_period_id, body=body)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the scope this uniquely identifies the Timeline. | [required] 
 **closed_period_id** | **str**| The id of the Closed Period. Together with the scope and code of the Timeline,              this uniquely identifies the ClosedPeriod | [required] 
 **body** | **object**| Not in use at the moment | [optional] 

### Return type

[**ClosedPeriod**](../model/ClosedPeriod.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The confirmed closed period |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **create_closed_period**
> ClosedPeriod createClosedPeriod = create_closed_period(scope, code, create_closed_period_request=create_closed_period_request)

[EXPERIMENTAL] CreateClosedPeriod: Create a new closed period against a timeline entity

Creates a new closed period against a timeline entity  Returns the newly created closed period entity with properties

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
create_closed_period_request = CreateClosedPeriodRequest()
api_response = api_instance.create_closed_period(scope, code, create_closed_period_request=create_closed_period_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the domain and scope this uniquely identifies the Timeline. | [required] 
 **create_closed_period_request** | [**CreateClosedPeriodRequest**](../model/CreateClosedPeriodRequest.md)| The request containing the details of the Closed Period | [optional] 

### Return type

[**ClosedPeriod**](../model/ClosedPeriod.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created closed period |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **create_closed_period_candidate**
> ClosedPeriod createClosedPeriodCandidate = create_closed_period_candidate(scope, code, create_closed_period_request=create_closed_period_request)

[EXPERIMENTAL] CreateClosedPeriodCandidate: Create a new closed period candidate against a timeline entity

Creates a new closed period candidate against a timeline entity  Returns the newly created closed period candidate entity with properties

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
create_closed_period_request = CreateClosedPeriodRequest()
api_response = api_instance.create_closed_period_candidate(scope, code, create_closed_period_request=create_closed_period_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the scope this uniquely identifies the Timeline. | [required] 
 **create_closed_period_request** | [**CreateClosedPeriodRequest**](../model/CreateClosedPeriodRequest.md)| The request containing the details of the Closed Period | [optional] 

### Return type

[**ClosedPeriod**](../model/ClosedPeriod.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created closed period |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **create_timeline**
> Timeline createTimeline = create_timeline(create_timeline_request=create_timeline_request)

[EXPERIMENTAL] CreateTimeline: Create a Timeline

Creates a Timeline. Returns the created Timeline at the current effectiveAt.  Note that Timelines are mono-temporal, however they can have Time-Variant Properties.  Upserted Properties will be returned at the latest AsAt and EffectiveAt

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
create_timeline_request = CreateTimelineRequest()
api_response = api_instance.create_timeline(create_timeline_request=create_timeline_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_timeline_request** | [**CreateTimelineRequest**](../model/CreateTimelineRequest.md)| The request containing the details of the Timeline | [optional] 

### Return type

[**Timeline**](../model/Timeline.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created Timeline |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **delete_timeline**
> DeletedEntityResponse deleteTimeline = delete_timeline(scope, code)

[EXPERIMENTAL] DeleteTimeline: Deletes a particular Timeline

The deletion will take effect from the Timeline deletion datetime.  i.e. will no longer exist at any asAt datetime after the asAt datetime of deletion.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
api_response = api_instance.delete_timeline(scope, code)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the domain and scope this uniquely              identifies the Timeline. | [required] 

### Return type

[**DeletedEntityResponse**](../model/DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The deleted entity metadata |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **get_closed_period**
> ClosedPeriod getClosedPeriod = get_closed_period(scope, code, closed_period_id, as_at=as_at, property_keys=property_keys)

[EXPERIMENTAL] GetClosedPeriod: Gets a Closed Period entity.

Retrieves one ClosedPeriod uniquely defined by the Timelines Scope/Code and a ClosedPeriodId.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
closed_period_id = 'closed_period_id_example' # str
as_at = '2013-10-20T19:20:30+01:00' # datetime (optional)
property_keys = ['property_keys_example'] # List[str] (optional)
api_response = api_instance.get_closed_period(scope, code, closed_period_id, as_at=as_at, property_keys=property_keys)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Timeline. | [required] 
 **code** | **str**| The code of the Timeline. Together with the scope this uniquely              identifies the Timeline. | [required] 
 **closed_period_id** | **str**| The id of the Closed Period. Together with the scope and code of the Timeline,              this uniquely identifies the ClosedPeriod | [required] 
 **as_at** | **datetime**| The asAt datetime at which to retrieve the ClosedPeriod definition. Defaults to return              the latest version of the definition if not specified. | [optional] 
 **property_keys** | [**List[str]**](../model/str.md)| A list of property keys from the &#39;ClosedPeriod&#39; domain to decorate onto              the ClosedPeriod.              These must have the format {domain}/{scope}/{code}, for example &#39;ClosedPeriod/system/Name&#39;. | [optional] 

### Return type

[**ClosedPeriod**](../model/ClosedPeriod.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested closed period |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **get_closed_period_history**
> ResourceListOfClosedPeriodVersion getClosedPeriodHistory = get_closed_period_history(scope, code, closed_period_id, as_at=as_at)

[EXPERIMENTAL] GetClosedPeriodHistory: [EXPERIMENTAL] List the versions of a Closed Period

Lists every version of a Closed Period, oldest first, with why it was written and the cut-offs it was left with.  To read a Closed Period, or holdings or transactions on its Timeline, as an earlier version left them, query with  asAt set to that version's versionAsAt. The closes are the versions whose causes include Created, Reclosed,  CloseAsAtsRaised, PredecessorReclosed or PostCloseActivitiesChanged. The Closed Period's version.asAtVersionNumber  counts every change, including renames, so it is not a count of closes. A deleted Closed Period has no history.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
closed_period_id = 'closed_period_id_example' # str
as_at = '2013-10-20T19:20:30+01:00' # datetime (optional)
api_response = api_instance.get_closed_period_history(scope, code, closed_period_id, as_at=as_at)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the scope this uniquely identifies the Timeline. | [required] 
 **closed_period_id** | **str**| The id of the Closed Period. | [required] 
 **as_at** | **datetime**| The asAt datetime up to which to list versions. Defaults to the latest. | [optional] 

### Return type

[**ResourceListOfClosedPeriodVersion**](../model/ResourceListOfClosedPeriodVersion.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The versions of the Closed Period |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **get_timeline**
> Timeline getTimeline = get_timeline(scope, code, as_at=as_at, effective_at=effective_at, property_keys=property_keys)

[EXPERIMENTAL] GetTimeline: Get a single Timeline by scope and code.

Retrieves one Timeline by scope and code.  Timelines are mono-temporal. The EffectiveAt is only applied to Time-Variant Properties.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
as_at = '2013-10-20T19:20:30+01:00' # datetime (optional)
effective_at = 'effective_at_example' # str (optional)
property_keys = ['property_keys_example'] # List[str] (optional)
api_response = api_instance.get_timeline(scope, code, as_at=as_at, effective_at=effective_at, property_keys=property_keys)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the scope this uniquely              identifies the Timeline. | [required] 
 **as_at** | **datetime**| The asAt datetime at which to retrieve the Timeline definition. Defaults to return              the latest version of the definition if not specified. | [optional] 
 **effective_at** | **str**| The effective datetime or cut label at which to retrieve the timeline properties.              Defaults to the current LUSID system datetime if not specified. | [optional] 
 **property_keys** | [**List[str]**](../model/str.md)| A list of property keys from the &#39;Timeline&#39; domain to decorate onto              the Timeline.              These must have the format {domain}/{scope}/{code}, for example &#39;Timeline/system/Name&#39;. | [optional] 

### Return type

[**Timeline**](../model/Timeline.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Timeline |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **list_closed_periods**
> PagedResourceListOfClosedPeriod listClosedPeriods = list_closed_periods(scope, code, as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by, property_keys=property_keys)

[EXPERIMENTAL] ListClosedPeriods: List ClosedPeriods for a specified Timeline.

List all the ClosedPeriods matching a particular criteria.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
as_at = '2013-10-20T19:20:30+01:00' # datetime (optional)
page = 'page_example' # str (optional)
limit = 56 # int (optional)
filter = 'filter_example' # str (optional)
sort_by = ['sort_by_example'] # List[str] (optional)
property_keys = ['property_keys_example'] # List[str] (optional)
api_response = api_instance.list_closed_periods(scope, code, as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by, property_keys=property_keys)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Timeline. | [required] 
 **code** | **str**| The code of the Timeline. | [required] 
 **as_at** | **datetime**| The asAt datetime at which to list the ClosedPeriods. Defaults to returning the latest version of each ClosedPeriod if not specified. | [optional] 
 **page** | **str**| The pagination token to use to continue listing ClosedPeriods; this              value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt              and asAt fields must not have changed since the original request. | [optional] 
 **limit** | **int**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] 
 **filter** | **str**| Expression to filter the results.              For example, to filter on the effectiveEnd, specify \&quot;effectiveEnd gt 2019-01-15T10:00:00\&quot;. For more information about filtering              results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] 
 **sort_by** | [**List[str]**](../model/str.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot; | [optional] 
 **property_keys** | [**List[str]**](../model/str.md)| A list of property keys from the &#39;ClosedPeriod&#39; domain to decorate onto each ClosedPeriod.              These must take the format {domain}/{scope}/{code}, for example &#39;ClosedPeriod/Account/id&#39;. | [optional] 

### Return type

[**PagedResourceListOfClosedPeriod**](../model/PagedResourceListOfClosedPeriod.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested ClosedPeriods. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **list_timelines**
> PagedResourceListOfTimeline listTimelines = list_timelines(as_at=as_at, effective_at=effective_at, page=page, limit=limit, filter=filter, sort_by=sort_by, property_keys=property_keys)

[EXPERIMENTAL] ListTimelines: List Timelines

List all the Timelines matching a particular criteria.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
as_at = '2013-10-20T19:20:30+01:00' # datetime (optional)
effective_at = 'effective_at_example' # str (optional)
page = 'page_example' # str (optional)
limit = 56 # int (optional)
filter = 'filter_example' # str (optional)
sort_by = ['sort_by_example'] # List[str] (optional)
property_keys = ['property_keys_example'] # List[str] (optional)
api_response = api_instance.list_timelines(as_at=as_at, effective_at=effective_at, page=page, limit=limit, filter=filter, sort_by=sort_by, property_keys=property_keys)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **as_at** | **datetime**| The asAt datetime at which to list the Timelines. Defaults to returning the latest version of each Timeline if not specified. | [optional] 
 **effective_at** | **str**| The effective datetime or cut label at which to list the Timelines.              Note that Timelines are monotemporal, the effectiveAt is for Timevariant Properties on the Timeline only.              Defaults to the current LUSID system datetime if not specified. | [optional] 
 **page** | **str**| The pagination token to use to continue listing Timelines; this              value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt              and asAt fields must not have changed since the original request. | [optional] 
 **limit** | **int**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] 
 **filter** | **str**| Expression to filter the results.              For example, to filter on the displayName, specify \&quot;displayName eq &#39;AccountingTimeline&#39;\&quot;. For more information about filtering              results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] 
 **sort_by** | [**List[str]**](../model/str.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot; | [optional] 
 **property_keys** | [**List[str]**](../model/str.md)| A list of property keys from the &#39;Timeline&#39; domain to decorate onto each Timeline.              These must take the format {domain}/{scope}/{code}, for example &#39;Timeline/Account/id&#39;. | [optional] 

### Return type

[**PagedResourceListOfTimeline**](../model/PagedResourceListOfTimeline.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Timelines. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **reclose_closed_period**
> RecloseClosedPeriodResponse recloseClosedPeriod = reclose_closed_period(scope, code, closed_period_id, reclose_closed_period_request)

[EXPERIMENTAL] RecloseClosedPeriod: [EXPERIMENTAL] Re-close a Closed Period at later cut-offs

Moves a Closed Period's cut-offs later so that activity booked since it was closed is included in it. Every later  Closed Period whose cut-offs would otherwise be earlier is raised to the same cut-off, and the first Closed Period  after those is given a new version too, because the activity it carried as true-ups moves back. All of this is  written in one step, so every version shares one asAt; the earlier versions stay readable with that asAt.  Cut-offs only move later and never past the latest asAt in LUSID. Re-closing does not check that the restated  periods' data still values; a recipe or market data that resolved at the old cut-off may not at the new one.  Closed Periods of Funds cannot be re-closed through this endpoint.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
closed_period_id = 'closed_period_id_example' # str
reclose_closed_period_request = RecloseClosedPeriodRequest()
api_response = api_instance.reclose_closed_period(scope, code, closed_period_id, reclose_closed_period_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the scope this uniquely identifies the Timeline. | [required] 
 **closed_period_id** | **str**| The id of the Closed Period to re-close. | [required] 
 **reclose_closed_period_request** | [**RecloseClosedPeriodRequest**](../model/RecloseClosedPeriodRequest.md)| The new cut-offs, an optional reason, and whether to only preview the changes. | [required] 

### Return type

[**RecloseClosedPeriodResponse**](../model/RecloseClosedPeriodResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The Closed Periods the re-close versioned |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **set_post_close_activity**
> ClosedPeriod setPostCloseActivity = set_post_close_activity(scope, code, closed_period_id, post_close_activities_request=post_close_activities_request)

[EXPERIMENTAL] SetPostCloseActivity: Sets post-close activities to a Closed Period.

This sets the given post-close activities to the given Closed Period.                **This is an overwriting action!**                The possible types of entity are:  * `PortfolioTransaction`,  * `Instrument`,  * `InstrumentEvent`,  * `InstrumentEventInstruction`,  * `PortfolioSettlementInstruction`, and,  * `Quote`.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
closed_period_id = 'closed_period_id_example' # str
post_close_activities_request = PostCloseActivitiesRequest()
api_response = api_instance.set_post_close_activity(scope, code, closed_period_id, post_close_activities_request=post_close_activities_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Timeline. | [required] 
 **code** | **str**| The code of the Timeline. | [required] 
 **closed_period_id** | **str**| The ID of the Closed Period.               This ID together with the scope and code of the Timeline uniquely defines the Closed Period. | [required] 
 **post_close_activities_request** | [**PostCloseActivitiesRequest**](../model/PostCloseActivitiesRequest.md)| This specifies a collection of post-close activities. | [optional] 

### Return type

[**ClosedPeriod**](../model/ClosedPeriod.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated Closed Period. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **unconfirm_closed_period**
> ClosedPeriod unconfirmClosedPeriod = unconfirm_closed_period(scope, code, closed_period_id, unconfirm_closed_period_request=unconfirm_closed_period_request)

[EXPERIMENTAL] UnconfirmClosedPeriod: Unconfirm a confirmed Closed Period against a Timeline Entity

Unconfirm a confirmed Closed Period against a Timeline Entity. By default only the latest confirmed  Closed Period may be unconfirmed. Setting deleteSubsequentPeriods on the request body allows any  confirmed Closed Period to be unconfirmed, deleting every Closed Period after it on the Timeline.

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
closed_period_id = 'closed_period_id_example' # str
unconfirm_closed_period_request = UnconfirmClosedPeriodRequest()
api_response = api_instance.unconfirm_closed_period(scope, code, closed_period_id, unconfirm_closed_period_request=unconfirm_closed_period_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the scope this uniquely identifies the Timeline. | [required] 
 **closed_period_id** | **str**| The id of the Closed Period. Together with the scope and code of the Timeline,              this uniquely identifies the ClosedPeriod. Must be the latest confirmed Closed Period unless              deleteSubsequentPeriods is set on the request body. | [required] 
 **unconfirm_closed_period_request** | [**UnconfirmClosedPeriodRequest**](../model/UnconfirmClosedPeriodRequest.md)| Controls whether a non-latest confirmed Closed Period may be unconfirmed. | [optional] 

### Return type

[**ClosedPeriod**](../model/ClosedPeriod.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The unconfirmed closed period |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **update_timeline**
> Timeline updateTimeline = update_timeline(scope, code, update_timeline_request=update_timeline_request)

[EXPERIMENTAL] UpdateTimeline: Update Timeline defined by scope and code

Overwrites an existing Timeline  Update request has the same required fields as Create apart from the id.  Returns the updated Timeline at the current effectiveAt.  Note that Timelines are mono-temporal, however they can have Time-Variant Properties.  Updated Properties will be returned at the latest AsAt and EffectiveAt

### Example

```python
api_instance = api_client_factory.build(TimelinesApi)
scope = 'scope_example' # str
code = 'code_example' # str
update_timeline_request = UpdateTimelineRequest()
api_response = api_instance.update_timeline(scope, code, update_timeline_request=update_timeline_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the specified Timeline. | [required] 
 **code** | **str**| The code of the specified Timeline. Together with the domain and scope this uniquely identifies the Timeline. | [required] 
 **update_timeline_request** | [**UpdateTimelineRequest**](../model/UpdateTimelineRequest.md)| The request containing the updated details of the Timeline | [optional] 

### Return type

[**Timeline**](../model/Timeline.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The updated version of the requested Timeline |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


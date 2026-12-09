# insights.CandelaTracesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_trace_diagram**](CandelaTracesApi.md#get_trace_diagram) | **GET** /insights/api/candelatraces/{traceId}/diagram | [EARLY ACCESS] GetTraceDiagram: Get the diagram representation for a specific trace.
[**get_trace_log**](CandelaTracesApi.md#get_trace_log) | **GET** /insights/api/candelatraces/{traceId} | [EARLY ACCESS] GetTraceLog: Get the log for a specific trace.
[**list_trace_event_logs**](CandelaTracesApi.md#list_trace_event_logs) | **GET** /insights/api/candelatraces/{traceId}/events | [EARLY ACCESS] ListTraceEventLogs: Get the trace event logs for a specific trace.
[**list_trace_logs**](CandelaTracesApi.md#list_trace_logs) | **GET** /insights/api/candelatraces | [EARLY ACCESS] ListTraceLogs: Get the logs for traces.


### Example

```python
from finbourne.sdk.exceptions import ApiException
from finbourne.sdk.extensions.configuration_options import ConfigurationOptions
from finbourne.sdk.services.insights.models import *

from finbourne.sdk.extensions import (
  SyncApiClientFactory
)

from finbourne.sdk.services.insights.api.candela_traces_api import CandelaTracesApi

# opts = ConfigurationOptions()
# opts.total_timeout_ms = 30_000

# uncomment the below to use an api client factory with overrides
# api_client_factory = SyncApiClientFactory(opts=opts)

api_client_factory = SyncApiClientFactory()
api_instance = api_client_factory.build(CandelaTracesApi)
```

---

# **get_trace_diagram**
> TraceDiagramResponse getTraceDiagram = get_trace_diagram(trace_id)

[EARLY ACCESS] GetTraceDiagram: Get the diagram representation for a specific trace.

### Example

```python
api_instance = api_client_factory.build(CandelaTracesApi)
trace_id = 'trace_id_example' # str
api_response = api_instance.get_trace_diagram(trace_id)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **trace_id** | **str**| The identifier of the trace. | [required] 

### Return type

[**TraceDiagramResponse**](../model/TraceDiagramResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **get_trace_log**
> TraceLog getTraceLog = get_trace_log(trace_id)

[EARLY ACCESS] GetTraceLog: Get the log for a specific trace.

### Example

```python
api_instance = api_client_factory.build(CandelaTracesApi)
trace_id = 'trace_id_example' # str
api_response = api_instance.get_trace_log(trace_id)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **trace_id** | **str**| The identifier of the request to obtain the log for. | [required] 

### Return type

[**TraceLog**](../model/TraceLog.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **list_trace_event_logs**
> ResourceListOfTraceEventLog listTraceEventLogs = list_trace_event_logs(trace_id, page=page, lookback=lookback)

[EARLY ACCESS] ListTraceEventLogs: Get the trace event logs for a specific trace.

A page can hold fewer than 10,000 events while more follow; keep following `nextPage` until it is absent. When a page cannot be returned, the response's `name` and HTTP status say what the caller should do: - 400 `InvalidParameterValue`: the page token decodes but is not a valid token for this trace. Reload the trace from its first page. - 400 `InvalidRequestFailure`, with an entry for `page` in `errors`: the page token is not base64, or is longer than 4500 characters. Reload the trace from its first page. - 400 with an entry for `lookback`: the lookback is not a duration from `PT0S` up to 3 years, or was supplied with `page`. - 400 `SearchFailed`: the query timed out. Try again. - 5xx: the query could not be run. Try again. - 404 `LogNotFound`: the trace does not exist, or the caller may not view trace logs.

### Example

```python
api_instance = api_client_factory.build(CandelaTracesApi)
trace_id = 'trace_id_example' # str
page = 'page_example' # str (optional)
lookback = 'lookback_example' # str (optional)
api_response = api_instance.list_trace_event_logs(trace_id, page=page, lookback=lookback)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **trace_id** | **str**| The identifier of the request to obtain the log for. | [required] 
 **page** | **str**| The page token returned as &#x60;nextPage&#x60; or &#x60;previousPage&#x60; by an earlier call for the same trace. | [optional] 
 **lookback** | **str**| Optional. Widens the search for the trace when its id does not start with the hour it was created in (&#x60;yyyyMMddHH&#x60;), as an ISO 8601 duration of whole units from &#x60;PT0S&#x60; up to 3 years (for example &#x60;PT24H&#x60;, &#x60;P30D&#x60; or &#x60;P3Y&#x60;; a year counts as 365 days and a month as 30 days). Defaults to 24 hours. Such a trace is looked for over the last 180 days and the lookback before them, and a trace created earlier than that is not found, so widen the lookback to see the recent events of a chat resumed long after it started. A trace whose id starts with its hour is looked for from that hour, whatever the lookback. Events are returned from an hour before the trace was created, over at most the last 180 days. Do not supply it with &#x60;page&#x60;: the page token keeps where the first page found the trace. Only applies when trace events are read directly from Trino; otherwise it is accepted and ignored. | [optional] 

### Return type

[**ResourceListOfTraceEventLog**](../model/ResourceListOfTraceEventLog.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **list_trace_logs**
> ResourceListOfTraceLog listTraceLogs = list_trace_logs(filter=filter, sort_by=sort_by, limit=limit, page=page)

[EARLY ACCESS] ListTraceLogs: Get the logs for traces.

### Example

```python
api_instance = api_client_factory.build(CandelaTracesApi)
filter = 'filter_example' # str (optional)
sort_by = 'sort_by_example' # str (optional)
limit = 56 # int (optional)
page = 'page_example' # str (optional)
api_response = api_instance.list_trace_logs(filter=filter, sort_by=sort_by, limit=limit, page=page)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **filter** | **str**| Expression to filter the result set. Read more about [filtering results from LUSID](https://support.lusid.com/filtering-results-from-lusid). | [optional] 
 **sort_by** | **str**| Order the results by these fields. Use the &#39;-&#39; sign to denote descending order e.g. -MyFieldName. Multiple fields can be denoted by a comma e.g. -MyFieldName,AnotherFieldName,-AFurtherFieldName | [optional] 
 **limit** | **int**| When paginating, only return this number of records. The minimum value is 0 and the maximum is 10000. | [optional] 
 **page** | **str**| Encoded pagwwwwe string returned from a previous search result that will retrieve the next page of data. When this field is supplied, filter and sortby fields should not be supplied. | [optional] 

### Return type

[**ResourceListOfTraceLog**](../model/ResourceListOfTraceLog.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


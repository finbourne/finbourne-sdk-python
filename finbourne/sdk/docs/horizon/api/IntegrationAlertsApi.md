# horizon.IntegrationAlertsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**acknowledge_alert**](IntegrationAlertsApi.md#acknowledge_alert) | **POST** /horizon/api/integrations/alerts/{alertId}/acknowledge | [EXPERIMENTAL] AcknowledgeAlert: Acknowledge an alert
[**dismiss_alert**](IntegrationAlertsApi.md#dismiss_alert) | **POST** /horizon/api/integrations/alerts/{alertId}/dismiss | [EXPERIMENTAL] DismissAlert: Dismiss an alert
[**list_alerts**](IntegrationAlertsApi.md#list_alerts) | **GET** /horizon/api/integrations/alerts | [EXPERIMENTAL] ListAlerts: List open alerts
[**snooze_alert**](IntegrationAlertsApi.md#snooze_alert) | **POST** /horizon/api/integrations/alerts/{alertId}/snooze | [EXPERIMENTAL] SnoozeAlert: Snooze an alert


### Example

```python
from finbourne.sdk.exceptions import ApiException
from finbourne.sdk.extensions.configuration_options import ConfigurationOptions
from finbourne.sdk.services.horizon.models import *

from finbourne.sdk.extensions import (
  SyncApiClientFactory
)

from finbourne.sdk.services.horizon.api.integration_alerts_api import IntegrationAlertsApi

# opts = ConfigurationOptions()
# opts.total_timeout_ms = 30_000

# uncomment the below to use an api client factory with overrides
# api_client_factory = SyncApiClientFactory(opts=opts)

api_client_factory = SyncApiClientFactory()
api_instance = api_client_factory.build(IntegrationAlertsApi)
```

---

# **acknowledge_alert**
> IntegrationAlertResponse acknowledgeAlert = acknowledge_alert(alert_id, alert_note_request=alert_note_request)

[EXPERIMENTAL] AcknowledgeAlert: Acknowledge an alert

Marks the alert as seen by the caller. It stays open until its condition clears or it is dismissed, but it is not notified again. The user must be entitled to acknowledge alerts on the instance's integration.

### Example

```python
api_instance = api_client_factory.build(IntegrationAlertsApi)
alert_id = 56 # int
alert_note_request = AlertNoteRequest()
api_response = api_instance.acknowledge_alert(alert_id, alert_note_request=alert_note_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **alert_id** | **int**| The alert&#39;s identifier, as returned by the list. | [required] 
 **alert_note_request** | [**AlertNoteRequest**](../model/AlertNoteRequest.md)| An optional note on why. | [optional] 

### Return type

[**IntegrationAlertResponse**](../model/IntegrationAlertResponse.md)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | The details of the input related failure |  -  |
**404** | The alert does not exist. |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **dismiss_alert**
> IntegrationAlertResponse dismissAlert = dismiss_alert(alert_id, alert_note_request=alert_note_request)

[EXPERIMENTAL] DismissAlert: Dismiss an alert

Resolves the alert by hand with the reason ManualDismiss. The condition is not re-raised for the same occurrence. The user must be entitled to dismiss alerts on the instance's integration.

### Example

```python
api_instance = api_client_factory.build(IntegrationAlertsApi)
alert_id = 56 # int
alert_note_request = AlertNoteRequest()
api_response = api_instance.dismiss_alert(alert_id, alert_note_request=alert_note_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **alert_id** | **int**| The alert&#39;s identifier, as returned by the list. | [required] 
 **alert_note_request** | [**AlertNoteRequest**](../model/AlertNoteRequest.md)| An optional note on why. | [optional] 

### Return type

[**IntegrationAlertResponse**](../model/IntegrationAlertResponse.md)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | The details of the input related failure |  -  |
**404** | The alert does not exist. |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **list_alerts**
> PagedResourceListOfIntegrationAlertResponse listAlerts = list_alerts(integration_types=integration_types, rule_types=rule_types, severities=severities, instance_id=instance_id, include_snoozed=include_snoozed, limit=limit, page=page)

[EXPERIMENTAL] ListAlerts: List open alerts

Returns the open alerts on the instances of every integration the caller may read alerts for, most severe and most recent first, one page at a time. Resolved alerts are not returned.

### Example

```python
api_instance = api_client_factory.build(IntegrationAlertsApi)
integration_types = ['integration_types_example'] # List[str] (optional)
rule_types = ['rule_types_example'] # List[str] (optional)
severities = ['severities_example'] # List[str] (optional)
instance_id = 'instance_id_example' # str (optional)
include_snoozed = False # bool (optional)
limit = 100 # int (optional)
page = '' # str (optional)
api_response = api_instance.list_alerts(integration_types=integration_types, rule_types=rule_types, severities=severities, instance_id=instance_id, include_snoozed=include_snoozed, limit=limit, page=page)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_types** | [**List[str]**](../model/str.md)| Only alerts on instances of these integration types. | [optional] 
 **rule_types** | [**List[str]**](../model/str.md)| Only alerts raised by these rule types, e.g. MustStartBy. | [optional] 
 **severities** | [**List[str]**](../model/str.md)| Only alerts at these severities, e.g. Critical or High. | [optional] 
 **instance_id** | **str**| Only alerts on this instance. | [optional] 
 **include_snoozed** | **bool**| Also return alerts whose rule on the instance is under a snooze. False when omitted. | [optional] [default to False]
 **limit** | **int**| When paginating, limit the results to this number. 100 when omitted, and at most 500. | [optional] [default to 100]
 **page** | **str**| The pagination token from the previous response; the filters must be unchanged. | [optional] [default to &#39;&#39;]

### Return type

[**PagedResourceListOfIntegrationAlertResponse**](../model/PagedResourceListOfIntegrationAlertResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **snooze_alert**
> IntegrationAlertResponse snoozeAlert = snooze_alert(alert_id, alert_snooze_request)

[EXPERIMENTAL] SnoozeAlert: Snooze an alert

Silences the alert, and any new alert of the same rule on the same instance, until the given instant, which must be in the future and at most 30 days away. The alert stays open and is hidden from the list unless snoozed alerts are asked for. The user must be entitled to snooze alerts on the instance's integration.

### Example

```python
api_instance = api_client_factory.build(IntegrationAlertsApi)
alert_id = 56 # int
alert_snooze_request = AlertSnoozeRequest()
api_response = api_instance.snooze_alert(alert_id, alert_snooze_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **alert_id** | **int**| The alert&#39;s identifier, as returned by the list. | [required] 
 **alert_snooze_request** | [**AlertSnoozeRequest**](../model/AlertSnoozeRequest.md)| When the snooze ends and an optional note on why. | [required] 

### Return type

[**IntegrationAlertResponse**](../model/IntegrationAlertResponse.md)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | The details of the input related failure |  -  |
**404** | The alert does not exist. |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


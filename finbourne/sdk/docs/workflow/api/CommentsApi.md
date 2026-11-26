# workflow.CommentsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_task_comment**](CommentsApi.md#create_task_comment) | **POST** /workflow/api/tasks/{id}/comments | [EXPERIMENTAL] CreateTaskComment: Add a Comment to a Task
[**list_task_comments**](CommentsApi.md#list_task_comments) | **GET** /workflow/api/tasks/{id}/comments | [EXPERIMENTAL] ListTaskComments: List the Comments of a Task


### Example

```python
from finbourne.sdk.exceptions import ApiException
from finbourne.sdk.extensions.configuration_options import ConfigurationOptions
from finbourne.sdk.services.workflow.models import *

from finbourne.sdk.extensions import (
  SyncApiClientFactory
)

from finbourne.sdk.services.workflow.api.comments_api import CommentsApi

# opts = ConfigurationOptions()
# opts.total_timeout_ms = 30_000

# uncomment the below to use an api client factory with overrides
# api_client_factory = SyncApiClientFactory(opts=opts)

api_client_factory = SyncApiClientFactory()
api_instance = api_client_factory.build(CommentsApi)
```

---

# **create_task_comment**
> TaskComment createTaskComment = create_task_comment(id, create_task_comment_request)

[EXPERIMENTAL] CreateTaskComment: Add a Comment to a Task

Adding a Comment does not change the state of the Task, fire any of its triggers or run any of its             actions. The author of the Comment is the user making the request

### Example

```python
api_instance = api_client_factory.build(CommentsApi)
id = 'id_example' # str
create_task_comment_request = CreateTaskCommentRequest()
api_response = api_instance.create_task_comment(id, create_task_comment_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The Id of the Task to add the Comment to | [required] 
 **create_task_comment_request** | [**CreateTaskCommentRequest**](../model/CreateTaskCommentRequest.md)| The Comment to add | [required] 

### Return type

[**TaskComment**](../model/TaskComment.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | The details of the input related failure |  -  |
**404** | Task not found. |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **list_task_comments**
> PagedResourceListOfTaskComment listTaskComments = list_task_comments(id, as_at=as_at, filter=filter, limit=limit, page=page)

[EXPERIMENTAL] ListTaskComments: List the Comments of a Task

### Example

```python
api_instance = api_client_factory.build(CommentsApi)
id = 'id_example' # str
as_at = '2013-10-20T19:20:30+01:00' # datetime (optional)
filter = 'filter_example' # str (optional)
limit = 10 # int (optional)
page = 'page_example' # str (optional)
api_response = api_instance.list_task_comments(id, as_at=as_at, filter=filter, limit=limit, page=page)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The Id of the Task that owns the Comments | [required] 
 **as_at** | **datetime**| The asAt datetime at which to list the Comments and to find the Task that owns them. A Task             that has since been deleted still lists its Comments at an asAt from before it was deleted. Defaults to the             latest version of the Task and of each Comment if not specified. | [optional] 
 **filter** | **str**| Expression to filter the result set. Read more about filtering results from LUSID here:             https://support.lusid.com/filtering-results-from-lusid. | [optional] 
 **limit** | **int**| When paginating, limit the number of returned results to this many. | [optional] [default to 10]
 **page** | **str**| The pagination token to use to continue listing Comments from a previous call to list             Comments. This value is returned from the previous call. If a pagination token is provided the filter and             asAt fields must not have changed since the original request. | [optional] 

### Return type

[**PagedResourceListOfTaskComment**](../model/PagedResourceListOfTaskComment.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | The details of the input related failure |  -  |
**404** | Task not found. |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


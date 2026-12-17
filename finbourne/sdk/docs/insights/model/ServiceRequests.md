# ServiceRequests

The request volume, counts by status and server-error rate for a single service over the window.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **service** | **str** | Optional | The name of the service (application) that handled the requests. |
| **total_requests** | **int** | Optional | The number of requests over the window, or null if not reported. |
| **requests2xx** | **int** | Optional | The number of requests over the window that returned a 2xx status code, or null if not reported. |
| **requests3xx** | **int** | Optional | The number of requests over the window that returned a 3xx status code, or null if not reported. |
| **requests4xx** | **int** | Optional | The number of requests over the window that returned a 4xx status code, or null if not reported. |
| **requests5xx** | **int** | Optional | The number of requests over the window that returned a 5xx status code, or null if not reported. |
| **requests400** | **int** | Optional | The number of requests over the window that returned 400 Bad Request, or null if not reported. |
| **requests401** | **int** | Optional | The number of requests over the window that returned 401 Unauthorized, or null if not reported. |
| **requests403** | **int** | Optional | The number of requests over the window that returned 403 Forbidden, or null if not reported. |
| **requests429** | **int** | Optional | The number of requests over the window that returned 429 Too Many Requests, or null if not reported. |
| **pct5xx** | **float** | Optional | The percentage of requests that returned a 5xx status code, or null if not reported. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.insights.models.ServiceRequests import ServiceRequests

instance = ServiceRequests(
    service="...",  # optional — The name of the service (application) that handled the requests.
    total_requests=0,  # optional — The number of requests over the window, or null if not reported.
    requests2xx=0,  # optional — The number of requests over the window that returned a 2xx status code, or null if not reported.
    requests3xx=0,  # optional — The number of requests over the window that returned a 3xx status code, or null if not reported.
    requests4xx=0,  # optional — The number of requests over the window that returned a 4xx status code, or null if not reported.
    requests5xx=0,  # optional — The number of requests over the window that returned a 5xx status code, or null if not reported.
    requests400=0,  # optional — The number of requests over the window that returned 400 Bad Request, or null if not reported.
    requests401=0,  # optional — The number of requests over the window that returned 401 Unauthorized, or null if not reported.
    requests403=0,  # optional — The number of requests over the window that returned 403 Forbidden, or null if not reported.
    requests429=0,  # optional — The number of requests over the window that returned 429 Too Many Requests, or null if not reported.
    pct5xx=0.0  # optional — The percentage of requests that returned a 5xx status code, or null if not reported.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


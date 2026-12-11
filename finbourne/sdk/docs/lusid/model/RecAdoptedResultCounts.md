# RecAdoptedResultCounts

Counts for the results of earlier instances that a result set currently adopts.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **total** | **int** | Required | The number of results this result set currently adopts. |
| **by_review_status** | [RecResultCountByReviewStatus](RecResultCountByReviewStatus.md) | Required | *No description available.* |
| **open_exceptions** | [RecOpenExceptionCounts](RecOpenExceptionCounts.md) | Required | *No description available.* |
| **closed_exceptions** | [RecClosedExceptionCounts](RecClosedExceptionCounts.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecAdoptedResultCounts import RecAdoptedResultCounts

instance = RecAdoptedResultCounts(
    total=0,  # required — The number of results this result set currently adopts.
    by_review_status=RecResultCountByReviewStatus(...),  # required
    open_exceptions=RecOpenExceptionCounts(...),  # required
    closed_exceptions=RecClosedExceptionCounts(...)  # required
)
```

- [RecResultCountByReviewStatus](RecResultCountByReviewStatus.md)
- [RecOpenExceptionCounts](RecOpenExceptionCounts.md)
- [RecClosedExceptionCounts](RecClosedExceptionCounts.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


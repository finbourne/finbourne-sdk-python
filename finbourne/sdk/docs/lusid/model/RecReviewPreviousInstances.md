# RecReviewPreviousInstances

Whether a run takes over the review of open exceptions that earlier, locked instances left behind.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **adopt_and_review_open_exceptions** | **bool** | Required | Whether each run adopts the open exceptions that earlier, locked instances left behind. An adopted result stays a result of its own instance. The adopting run sets its review status to Required, and the result set of the same rec type counts it in its adopted counts and its review counts. |
| **rec_types** | **List[str]** | Optional | The rec types whose runs adopt. Each must be a rec type the definition reconciles. Null or empty means every rec type of the definition. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecReviewPreviousInstances import RecReviewPreviousInstances

instance = RecReviewPreviousInstances(
    adopt_and_review_open_exceptions=True,  # required — Whether each run adopts the open exceptions that earlier, locked instances left behind. An adopted result stays a result of its own instance. The adopting run sets its review status to Required, and the result set of the same rec type counts it in its adopted counts and its review counts.
    rec_types=  # optional — The rec types whose runs adopt. Each must be a rec type the definition reconciles. Null or empty means every rec type of the definition.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


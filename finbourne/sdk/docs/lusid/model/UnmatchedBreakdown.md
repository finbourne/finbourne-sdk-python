# UnmatchedBreakdown

What a reserved unmatched sub-bucket holds: the amount routed to it and how many journal entry lines matched no  bucket filter to produce it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **no_filter_match** | **float** | Required | The amount in the bucket over the period from journal entry lines that matched no bucket&#39;s filter. |
| **no_filter_match_count** | **int** | Required | How many journal entry lines produced that amount. On a share class node it counts the lines booked to the class and the fund-level and allocation group lines it takes a share of; on the fund node it counts every line once. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.UnmatchedBreakdown import UnmatchedBreakdown

instance = UnmatchedBreakdown(
    no_filter_match=0.0,  # required — The amount in the bucket over the period from journal entry lines that matched no bucket&#39;s filter.
    no_filter_match_count=0  # required — How many journal entry lines produced that amount. On a share class node it counts the lines booked to the class and the fund-level and allocation group lines it takes a share of; on the fund node it counts every line once.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# IgnoredDistributionTag

A distribution character tag the run did not pool by, on one account's lines.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **gl_code** | **str** | Required | The general ledger account of the tagged lines. |
| **line_count** | **int** | Required | How many of the account&#39;s lines carried the ignored tag. |
| **amount** | **float** | Required | The journal amount of the tagged lines, debits positive. |
| **reason** | **str** | Required | Why the tag was ignored. Available values: NotPnlLine (the tagged line is not a profit and loss line, such as the cash leg of a tagged journal), CapabilityForbidden (the fund&#39;s DistributionCharacterSource capability is Forbidden, so characters come from buckets alone). |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.IgnoredDistributionTag import IgnoredDistributionTag

instance = IgnoredDistributionTag(
    gl_code="...",  # required — The general ledger account of the tagged lines.
    line_count=0,  # required — How many of the account&#39;s lines carried the ignored tag.
    amount=0.0,  # required — The journal amount of the tagged lines, debits positive.
    reason="..."  # required — Why the tag was ignored. Available values: NotPnlLine (the tagged line is not a profit and loss line, such as the cash leg of a tagged journal), CapabilityForbidden (the fund&#39;s DistributionCharacterSource capability is Forbidden, so characters come from buckets alone).
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


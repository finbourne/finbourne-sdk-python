# AllocationEventNoticeCumulative

Cumulative balances to date for a partner on a notice.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **contributions** | **float** | Required | Cumulative contributions after the event. |
| **distributions** | **float** | Required | Cumulative distributions after the event, tax withheld on the partner&#39;s behalf included, as the capital account&#39;s distributions row counts them. |
| **recallable** | **float** | Required | Cumulative recallable distributions after the event. |
| **tax_withheld** | **float** | Required | Tax withheld from the partner&#39;s distributions to date and paid to the tax authority on its behalf: counted in the cumulative distributions, so the cash the partner actually received is distributions less this. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventNoticeCumulative import AllocationEventNoticeCumulative

instance = AllocationEventNoticeCumulative(
    contributions=0.0,  # required — Cumulative contributions after the event.
    distributions=0.0,  # required — Cumulative distributions after the event, tax withheld on the partner&#39;s behalf included, as the capital account&#39;s distributions row counts them.
    recallable=0.0,  # required — Cumulative recallable distributions after the event.
    tax_withheld=0.0  # required — Tax withheld from the partner&#39;s distributions to date and paid to the tax authority on its behalf: counted in the cumulative distributions, so the cash the partner actually received is distributions less this.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


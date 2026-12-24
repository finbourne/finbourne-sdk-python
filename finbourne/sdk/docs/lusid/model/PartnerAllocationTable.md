# PartnerAllocationTable

A partner allocation table as it is stored: the amounts of one period's profit and loss an accountant supplied for  a partnership fund, with where the table is in its life and how many contents it has held.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **fund_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **period_start** | **datetime** | Required | The start of the period the amounts belong to, exclusive. A date: midnight UTC. |
| **period_end** | **datetime** | Required | The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period. |
| **complete** | **bool** | Required | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. |
| **complete_buckets** | **List[str]** | Required | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. |
| **rows** | [List[PartnerAllocationTableRow]](PartnerAllocationTableRow.md) | Required | The amounts supplied, in the order they were supplied. |
| **status** | **str** | Required | Where the table is in its life. Available values: Draft, Computed, Booked, Reversed. A table is a Draft when it is created and when its content is replaced, and Computed once a dry run of it has passed. |
| **version** | **int** | Required | Counts the contents the table has held: 1 when it is created, and one more each time its content is replaced. A change of status alone leaves it as it is. |
| **as_at** | **datetime** | Required | The asAt datetime at which the table reads this way. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerAllocationTable import PartnerAllocationTable

instance = PartnerAllocationTable(
    id=ResourceId(...),  # required
    fund_id=ResourceId(...),  # required
    period_start=datetime.now(),  # required — The start of the period the amounts belong to, exclusive. A date: midnight UTC.
    period_end=datetime.now(),  # required — The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period.
    complete=True,  # required — Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false.
    complete_buckets=,  # required — The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole.
    rows=[],  # required — The amounts supplied, in the order they were supplied.
    status="...",  # required — Where the table is in its life. Available values: Draft, Computed, Booked, Reversed. A table is a Draft when it is created and when its content is replaced, and Computed once a dry run of it has passed.
    version=0,  # required — Counts the contents the table has held: 1 when it is created, and one more each time its content is replaced. A change of status alone leaves it as it is.
    as_at=datetime.now()  # required — The asAt datetime at which the table reads this way.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [PartnerAllocationTableRow](PartnerAllocationTableRow.md) — used in `rows`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


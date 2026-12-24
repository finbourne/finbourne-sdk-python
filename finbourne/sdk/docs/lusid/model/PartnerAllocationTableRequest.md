# PartnerAllocationTableRequest

The request to supply a partner allocation table for a partnership fund: the amounts of one period's profit and  loss that each investor record takes exactly, bucket by bucket.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **code** | **str** | Required | The code of the table. Together with the scope of the fund this uniquely identifies the table. |
| **period_start** | **datetime** | Required | The start of the period the amounts belong to, exclusive. A date: midnight UTC. |
| **period_end** | **datetime** | Required | The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period. |
| **complete** | **bool** | Optional | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. |
| **complete_buckets** | **List[str]** | Optional | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. |
| **rows** | [List[PartnerAllocationTableRow]](PartnerAllocationTableRow.md) | Required | The amounts supplied, in the order they were supplied. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerAllocationTableRequest import PartnerAllocationTableRequest

instance = PartnerAllocationTableRequest(
    code="...",  # required — The code of the table. Together with the scope of the fund this uniquely identifies the table.
    period_start=datetime.now(),  # required — The start of the period the amounts belong to, exclusive. A date: midnight UTC.
    period_end=datetime.now(),  # required — The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period.
    complete=True,  # optional — Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false.
    complete_buckets=,  # optional — The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole.
    rows=[]  # required — The amounts supplied, in the order they were supplied.
)
```

- [PartnerAllocationTableRow](PartnerAllocationTableRow.md) — used in `rows`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


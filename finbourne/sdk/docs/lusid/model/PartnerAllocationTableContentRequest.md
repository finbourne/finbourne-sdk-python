# PartnerAllocationTableContentRequest

The request to replace the content of a partner allocation table: its declarations of completeness and its rows.  The table keeps its fund and its period.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **complete** | **bool** | Optional | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. |
| **complete_buckets** | **List[str]** | Optional | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. |
| **rows** | [List[PartnerAllocationTableRow]](PartnerAllocationTableRow.md) | Required | The amounts supplied, in the order they were supplied. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerAllocationTableContentRequest import PartnerAllocationTableContentRequest

instance = PartnerAllocationTableContentRequest(
    complete=True,  # optional — Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false.
    complete_buckets=,  # optional — The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole.
    rows=[]  # required — The amounts supplied, in the order they were supplied.
)
```

- [PartnerAllocationTableRow](PartnerAllocationTableRow.md) — used in `rows`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


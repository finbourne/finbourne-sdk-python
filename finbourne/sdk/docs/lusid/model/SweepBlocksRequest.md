# SweepBlocksRequest

A request to sweep blocks, either those specified or all unswept blocks.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **block_ids** | [List[ResourceId]](ResourceId.md) | Optional | The identifiers of the blocks to sweep. Required unless sweepAll is true, and must not be provided when it is. |
| **sweep_all** | **bool** | Optional | When true, sweep all unswept blocks. It cannot be set to true when blockIds are set. |
| **latest_allowable_modification_time** | **str** | Required | Timestamp, cut label or tenor. A block can only be swept if it was created, and none of its executions or allocations were modified, at or before this time. A tenor is relative to the current time, for example &#39;1D&#39; means one day ago. A business day tenor, for example &#39;1BD&#39;, requires calendarId. A tenor cannot go back further than 1 January 1900. For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) |
| **calendar_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SweepBlocksRequest import SweepBlocksRequest

instance = SweepBlocksRequest(
    block_ids=[],  # optional — The identifiers of the blocks to sweep. Required unless sweepAll is true, and must not be provided when it is.
    sweep_all=True,  # optional — When true, sweep all unswept blocks. It cannot be set to true when blockIds are set.
    latest_allowable_modification_time="...",  # required — Timestamp, cut label or tenor. A block can only be swept if it was created, and none of its executions or allocations were modified, at or before this time. A tenor is relative to the current time, for example &#39;1D&#39; means one day ago. A business day tenor, for example &#39;1BD&#39;, requires calendarId. A tenor cannot go back further than 1 January 1900. For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid)
    calendar_id=ResourceId(...)  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md) — used in `block_ids`
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


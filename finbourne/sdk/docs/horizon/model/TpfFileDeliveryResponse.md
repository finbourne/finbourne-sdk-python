# TpfFileDeliveryResponse

Response model for TPF file delivery search results
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **run_id** | **str** | Optional | The run id of the latest execution attempt in this row&#39;s run chain (the root run, its automatic retries and resends); equals referenceId when the chain has a single attempt or no recorded execution. |
| **run_start_time** | **datetime** | Optional | When the row&#39;s root run started (the batch start), not the latest attempt&#39;s start. |
| **file_name** | **str** | Required | *No description available.* |
| **generated_at** | **datetime** | Required | When the file was built, or when the attempt failed before a file was built. |
| **row_count** | **int** | Required | *No description available.* |
| **file_hash** | **str** | Optional | *No description available.* |
| **destination_type** | **str** | Required | *No description available.* |
| **destination_path** | **str** | Optional | *No description available.* |
| **destination_status** | **str** | Required | *No description available.* |
| **destination_error** | **str** | Optional | *No description available.* |
| **destination_name** | **str** | Optional | *No description available.* |
| **file_uuid** | **UUID** | Required | *No description available.* |
| **can_resend** | **bool** | Required | Whether a resend can be requested: the data the file is rebuilt from is still retained and the instance is enabled. |
| **delivered_at** | **datetime** | Optional | When the file reached the destination; null for a Failed or Pending row. |
| **attempt** | **int** | Optional | The highest attempt number (1-based) made for this delivery&#39;s run, including automatic retries and resends. |
| **reference_id** | **str** | Optional | The root run id of this row&#39;s run chain, the same value run history reports as referenceId. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.TpfFileDeliveryResponse import TpfFileDeliveryResponse

instance = TpfFileDeliveryResponse(
    run_id="...",  # optional — The run id of the latest execution attempt in this row&#39;s run chain (the root run, its automatic retries and resends); equals referenceId when the chain has a single attempt or no recorded execution.
    run_start_time=datetime.now(),  # optional — When the row&#39;s root run started (the batch start), not the latest attempt&#39;s start.
    file_name="...",  # required
    generated_at=datetime.now(),  # required — When the file was built, or when the attempt failed before a file was built.
    row_count=0,  # required
    file_hash="...",  # optional
    destination_type="...",  # required
    destination_path="...",  # optional
    destination_status="...",  # required
    destination_error="...",  # optional
    destination_name="...",  # optional
    file_uuid="...",  # required
    can_resend=True,  # required — Whether a resend can be requested: the data the file is rebuilt from is still retained and the instance is enabled.
    delivered_at=datetime.now(),  # optional — When the file reached the destination; null for a Failed or Pending row.
    attempt=0,  # optional — The highest attempt number (1-based) made for this delivery&#39;s run, including automatic retries and resends.
    reference_id="..."  # optional — The root run id of this row&#39;s run chain, the same value run history reports as referenceId.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


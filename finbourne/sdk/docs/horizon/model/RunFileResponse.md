# RunFileResponse

One delivery of a file to one destination within a run, keyed by FileUuid. A file sent to two destinations appears as two rows, so Destinations always holds exactly one element.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **file_name** | **str** | Required | *No description available.* |
| **generated_at** | **datetime** | Required | When the file was built, or when the attempt failed before a file was built. |
| **row_count** | **int** | Required | *No description available.* |
| **file_hash** | **str** | Required | *No description available.* |
| **encrypted** | **bool** | Required | *No description available.* |
| **destinations** | [List[FileDestinationResponse]](FileDestinationResponse.md) | Required | *No description available.* |
| **transaction_ids** | **List[str]** | Required | *No description available.* |
| **file_uuid** | **UUID** | Required | *No description available.* |
| **failed_transaction_ids** | **List[str]** | Required | *No description available.* |
| **can_resend** | **bool** | Required | Whether a resend can be requested: the data the file is rebuilt from is still retained and the instance is enabled. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.RunFileResponse import RunFileResponse

instance = RunFileResponse(
    file_name="...",  # required
    generated_at=datetime.now(),  # required — When the file was built, or when the attempt failed before a file was built.
    row_count=0,  # required
    file_hash="...",  # required
    encrypted=True,  # required
    destinations=[],  # required
    transaction_ids=,  # required
    file_uuid="...",  # required
    failed_transaction_ids=,  # required
    can_resend=True  # required — Whether a resend can be requested: the data the file is rebuilt from is still retained and the instance is enabled.
)
```

- [FileDestinationResponse](FileDestinationResponse.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# PartialInstrumentCountsResponse

How many partial instruments a BlackRock Aladdin run detected, and how many of them the end-of-run resolution pass resolved, failed to resolve, or has still to process.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **run_id** | **str** | Required | The run these counts belong to, as returned by the execute endpoint. |
| **detected** | **int** | Required | Every partial instrument the run queued for resolution: the sum of the other three counts. |
| **resolved** | **int** | Required | Partial instruments the resolution pass replaced with the full instrument. |
| **failed** | **int** | Required | Partial instruments the resolution pass could not resolve. |
| **pending** | **int** | Required | Partial instruments the resolution pass has not processed yet. |
| **resolution_enabled** | **bool** | Required | Whether the instance had partial instrument resolution switched on when the run started. When it was off, nothing is queued, so zero counts do not mean the file had no partial instruments. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.PartialInstrumentCountsResponse import PartialInstrumentCountsResponse

instance = PartialInstrumentCountsResponse(
    run_id="...",  # required — The run these counts belong to, as returned by the execute endpoint.
    detected=0,  # required — Every partial instrument the run queued for resolution: the sum of the other three counts.
    resolved=0,  # required — Partial instruments the resolution pass replaced with the full instrument.
    failed=0,  # required — Partial instruments the resolution pass could not resolve.
    pending=0,  # required — Partial instruments the resolution pass has not processed yet.
    resolution_enabled=True  # required — Whether the instance had partial instrument resolution switched on when the run started. When it was off, nothing is queued, so zero counts do not mean the file had no partial instruments.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


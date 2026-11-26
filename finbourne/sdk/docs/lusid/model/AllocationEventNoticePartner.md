# AllocationEventNoticePartner

The partner a notice is addressed to.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **investor_record_id** | **str** | Required | The investor record identifier of the partner. |
| **display_name** | **str** | Optional | The display name of the partner. |
| **commitment** | **float** | Required | The partner&#39;s committed capital on the fund the event allocates over at the event date, summed over the lines the event allocates to there; for a partner looked through to, its line on the feeder. Never the partner&#39;s total across funds. |
| **lines** | [List[AllocationEventNoticePartnerLine]](AllocationEventNoticePartnerLine.md) | Optional | The register lines the partner was allocated on, one per line, each with the fund whose register holds it, its commitment at the event date and the partner&#39;s share landing on it. The shares sum to the net amount due before tax withheld. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventNoticePartner import AllocationEventNoticePartner

instance = AllocationEventNoticePartner(
    investor_record_id="...",  # required — The investor record identifier of the partner.
    display_name="...",  # optional — The display name of the partner.
    commitment=0.0,  # required — The partner&#39;s committed capital on the fund the event allocates over at the event date, summed over the lines the event allocates to there; for a partner looked through to, its line on the feeder. Never the partner&#39;s total across funds.
    lines=[]  # optional — The register lines the partner was allocated on, one per line, each with the fund whose register holds it, its commitment at the event date and the partner&#39;s share landing on it. The shares sum to the net amount due before tax withheld.
)
```

- [AllocationEventNoticePartnerLine](AllocationEventNoticePartnerLine.md) — used in `lines`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


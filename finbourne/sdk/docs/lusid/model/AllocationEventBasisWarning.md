# AllocationEventBasisWarning

One thing the basis source had to work around when it read the register for an Allocation Event.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **code** | **str** | Optional | The warning, for example MissingFeeRate or RoundingPartnerNotParticipant. |
| **investor_record_id** | **str** | Optional | The investor record the warning concerns, or absent when it concerns the event as a whole. |
| **commitment_line_id** | **str** | Optional | The commitment (register) line the warning concerns, for example the line a DealPaidInLineWeighsNothing warning found with nothing paid into the deal. Absent when the warning concerns the investor record or the event as a whole. |
| **origin_member_short_code** | **str** | Optional | The deal the warning concerns, as the short code of the structure member it originates from, for example the deal a DealPaidInLineWeighsNothing warning&#39;s line has paid nothing into. Absent when the warning concerns no one deal. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventBasisWarning import AllocationEventBasisWarning

instance = AllocationEventBasisWarning(
    code="...",  # optional — The warning, for example MissingFeeRate or RoundingPartnerNotParticipant.
    investor_record_id="...",  # optional — The investor record the warning concerns, or absent when it concerns the event as a whole.
    commitment_line_id="...",  # optional — The commitment (register) line the warning concerns, for example the line a DealPaidInLineWeighsNothing warning found with nothing paid into the deal. Absent when the warning concerns the investor record or the event as a whole.
    origin_member_short_code="..."  # optional — The deal the warning concerns, as the short code of the structure member it originates from, for example the deal a DealPaidInLineWeighsNothing warning&#39;s line has paid nothing into. Absent when the warning concerns no one deal.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


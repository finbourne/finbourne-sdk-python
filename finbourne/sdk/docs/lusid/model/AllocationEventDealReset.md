# AllocationEventDealReset

What an Equalisation event moved of one commitment line's paid-in in one deal, or at fund level, so that after the close the line holds its paid-in share there.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **investor_record_id** | **str** | Optional | The investor record that holds the line. |
| **commitment_line_id** | **str** | Optional | The commitment line whose paid-in moved. |
| **origin_member_short_code** | **str** | Optional | The deal the paid-in moved in. Absent means fund level: paid-in that no call named a deal for. |
| **amount** | **float** | Optional | What the line gained in the deal or at fund level, in the event currency; negative where it gave up. |
| **unrounded_share** | **float** | Optional | What the line holds in the deal or at fund level after the close, before rounding to the currency&#39;s minor unit. Later events that weight on paid-in for a deal use this figure. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventDealReset import AllocationEventDealReset

instance = AllocationEventDealReset(
    investor_record_id="...",  # optional — The investor record that holds the line.
    commitment_line_id="...",  # optional — The commitment line whose paid-in moved.
    origin_member_short_code="...",  # optional — The deal the paid-in moved in. Absent means fund level: paid-in that no call named a deal for.
    amount=0.0,  # optional — What the line gained in the deal or at fund level, in the event currency; negative where it gave up.
    unrounded_share=0.0  # optional — What the line holds in the deal or at fund level after the close, before rounding to the currency&#39;s minor unit. Later events that weight on paid-in for a deal use this figure.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# OpenCloseMovementRecord

One row of the open, close and movement report: the net asset economic buckets at the opening and closing  of the window, the period's movements by economic bucket, and the requested valuation metrics and  instrument properties, per instrument or per kept sub-holding key.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **holding_type** | **str** | Optional | The code for the type of the holding e.g. P, B, C, R, F etc. |
| **instrument_scope** | **str** | Optional | The unique Lusid Instrument Id (LUID) of the instrument that the holding is in. |
| **instrument_uid** | **str** | Optional | The unique Lusid Instrument Id (LUID) of the instrument that the holding is in. |
| **sub_holding_keys** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The values of the sub-holding keys the request kept separate. Empty when the row is consolidated to the instrument. |
| **currency** | **str** | Optional | The holding currency. |
| **opening** | [List[EconomicBucketAmount]](EconomicBucketAmount.md) | Optional | The net asset economic buckets at the opening of the window, from the opening valuation. Empty when nothing was held. Amounts follow the journal entry line sign convention: a long position&#39;s balances are positive. Note that the A2B report&#39;s signs are the opposite for gains. |
| **closing** | [List[EconomicBucketAmount]](EconomicBucketAmount.md) | Optional | The net asset economic buckets at the closing of the window, from the closing valuation. Empty when nothing is held. Signs as for the opening. The balances are the book figures: for a NAV type that elects the US wash sale rule, a loss the rule defers is in the movements (component &#39;WashSaleDeferral&#39;) and not in the opening or closing &#39;NA_Cost&#39; and &#39;NA_UnrealPriceGL&#39;. |
| **movements** | [List[EconomicBucketAmount]](EconomicBucketAmount.md) | Optional | The period&#39;s movements by economic bucket, component and variant, classified exactly as the journal entry lines classify them: the transaction lines of the window (cost flows in the NA buckets, carry, fees and realised gains in the PL buckets) plus the remeasurement of each net asset bucket between the two valuations, booked to its PL bucket. Signs follow the journal entry line convention, so income and gains are negative. The row reconciles as: closing &#x3D; opening + movements in NA buckets - movements in the remeasurement buckets (PL_UnrealPriceGL, PL_UnrealFXGL, PL_Accrued, PL_UnrealisedAmortised, PL_PIKAccrued, PL_DelayedCompensation); any residual is booked to PL_Rounding. A &#39;PL_UnrealPriceGL&#39; movement with the component &#39;WashSaleDeferral&#39; is not a remeasurement and is left out of that sum: the &#39;NA_Cost&#39; and &#39;NA_UnrealPriceGL&#39; movements of the same component offset each other. Where amortisation is recognised on a schedule, what is booked on a recognition date, or taken off by a sale, is already in the NA movements, so its PL_UnrealisedAmortised side is not subtracted. |
| **opening_metrics** | **Dict[str, Optional[float]]** | Optional | The requested valuation metrics at the opening of the window, keyed by address key. Absent when nothing was held; null where the metric is unavailable or differs across the consolidated holdings. |
| **closing_metrics** | **Dict[str, Optional[float]]** | Optional | The requested valuation metrics at the closing of the window, keyed by address key, as the opening metrics. |
| **properties** | [Dict[str, ModelProperty]](ModelProperty.md) | Optional | The properties which have been requested to be decorated onto the holding. These will be from the &#39;Instrument&#39; domain. |
| **errors** | [List[ResponseMetaData]](ResponseMetaData.md) | Optional | Any errors with the row are reported here, including metrics that could not be consolidated and reconciliation residuals beyond rounding. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.OpenCloseMovementRecord import OpenCloseMovementRecord

instance = OpenCloseMovementRecord(
    portfolio_id=ResourceId(...),  # optional
    holding_type="...",  # optional — The code for the type of the holding e.g. P, B, C, R, F etc.
    instrument_scope="...",  # optional — The unique Lusid Instrument Id (LUID) of the instrument that the holding is in.
    instrument_uid="...",  # optional — The unique Lusid Instrument Id (LUID) of the instrument that the holding is in.
    sub_holding_keys=PerpetualProperty(...),  # optional — The values of the sub-holding keys the request kept separate. Empty when the row is consolidated to the instrument.
    currency="...",  # optional — The holding currency.
    opening=[],  # optional — The net asset economic buckets at the opening of the window, from the opening valuation. Empty when nothing was held. Amounts follow the journal entry line sign convention: a long position&#39;s balances are positive. Note that the A2B report&#39;s signs are the opposite for gains.
    closing=[],  # optional — The net asset economic buckets at the closing of the window, from the closing valuation. Empty when nothing is held. Signs as for the opening. The balances are the book figures: for a NAV type that elects the US wash sale rule, a loss the rule defers is in the movements (component &#39;WashSaleDeferral&#39;) and not in the opening or closing &#39;NA_Cost&#39; and &#39;NA_UnrealPriceGL&#39;.
    movements=[],  # optional — The period&#39;s movements by economic bucket, component and variant, classified exactly as the journal entry lines classify them: the transaction lines of the window (cost flows in the NA buckets, carry, fees and realised gains in the PL buckets) plus the remeasurement of each net asset bucket between the two valuations, booked to its PL bucket. Signs follow the journal entry line convention, so income and gains are negative. The row reconciles as: closing &#x3D; opening + movements in NA buckets - movements in the remeasurement buckets (PL_UnrealPriceGL, PL_UnrealFXGL, PL_Accrued, PL_UnrealisedAmortised, PL_PIKAccrued, PL_DelayedCompensation); any residual is booked to PL_Rounding. A &#39;PL_UnrealPriceGL&#39; movement with the component &#39;WashSaleDeferral&#39; is not a remeasurement and is left out of that sum: the &#39;NA_Cost&#39; and &#39;NA_UnrealPriceGL&#39; movements of the same component offset each other. Where amortisation is recognised on a schedule, what is booked on a recognition date, or taken off by a sale, is already in the NA movements, so its PL_UnrealisedAmortised side is not subtracted.
    opening_metrics=,  # optional — The requested valuation metrics at the opening of the window, keyed by address key. Absent when nothing was held; null where the metric is unavailable or differs across the consolidated holdings.
    closing_metrics=,  # optional — The requested valuation metrics at the closing of the window, keyed by address key, as the opening metrics.
    properties=ModelProperty(...),  # optional — The properties which have been requested to be decorated onto the holding. These will be from the &#39;Instrument&#39; domain.
    errors=[]  # optional — Any errors with the row are reported here, including metrics that could not be consolidated and reconciliation residuals beyond rounding.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [PerpetualProperty](PerpetualProperty.md) — used in `sub_holding_keys`
- [EconomicBucketAmount](EconomicBucketAmount.md) — used in `opening`
- [EconomicBucketAmount](EconomicBucketAmount.md) — used in `closing`
- [EconomicBucketAmount](EconomicBucketAmount.md) — used in `movements`
- [ModelProperty](ModelProperty.md) — used in `properties`
- [ResponseMetaData](ResponseMetaData.md) — used in `errors`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


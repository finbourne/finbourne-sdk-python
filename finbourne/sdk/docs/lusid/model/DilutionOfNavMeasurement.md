# DilutionOfNavMeasurement

How the dilution of NAV a net cashflow causes was measured for a DilutionOfNav swing trigger or tier basis.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **side** | **str** | Required | The side the net cashflow trades at: Offer for a net inflow, Bid for a net outflow. |
| **struck_nav** | **float** | Optional | The fund&#39;s NAV as struck, the sum of its share classes&#39; NAVs in the fund currency. The spread is measured from it. |
| **side_nav_inc_ndc** | **float** | Optional | The fund&#39;s NAV at that side including notional dealing costs, in the fund currency, built from the market values and dealing costs the strike summed over its holdings. Absent when it could not be priced or the NAV type&#39;s valuation recipe does not publish it. |
| **spread_to_side_pct** | **float** | Optional | The spread from the struck NAV to the side as a percentage of the side: |side - struck| / side x 100. Absent when the side could not be priced. |
| **previous_nav** | **float** | Optional | The previous valuation point&#39;s NAV the dilution is a percentage of. Absent when there is none. |
| **measure** | **float** | Optional | The dilution of NAV: the net cashflow&#39;s magnitude times the spread to the side, as a percentage of the previous NAV. Absent when it could not be measured. |
| **withheld** | **bool** | Required | Whether the swing decision was withheld because the side could not be priced. A withheld decision blocks finalisation until a pricingMethodologyOverride is submitted. |
| **note** | **str** | Optional | Why the dilution could not be measured. Absent when it was. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.DilutionOfNavMeasurement import DilutionOfNavMeasurement

instance = DilutionOfNavMeasurement(
    side="...",  # required — The side the net cashflow trades at: Offer for a net inflow, Bid for a net outflow.
    struck_nav=0.0,  # optional — The fund&#39;s NAV as struck, the sum of its share classes&#39; NAVs in the fund currency. The spread is measured from it.
    side_nav_inc_ndc=0.0,  # optional — The fund&#39;s NAV at that side including notional dealing costs, in the fund currency, built from the market values and dealing costs the strike summed over its holdings. Absent when it could not be priced or the NAV type&#39;s valuation recipe does not publish it.
    spread_to_side_pct=0.0,  # optional — The spread from the struck NAV to the side as a percentage of the side: |side - struck| / side x 100. Absent when the side could not be priced.
    previous_nav=0.0,  # optional — The previous valuation point&#39;s NAV the dilution is a percentage of. Absent when there is none.
    measure=0.0,  # optional — The dilution of NAV: the net cashflow&#39;s magnitude times the spread to the side, as a percentage of the previous NAV. Absent when it could not be measured.
    withheld=True,  # required — Whether the swing decision was withheld because the side could not be priced. A withheld decision blocks finalisation until a pricingMethodologyOverride is submitted.
    note="..."  # optional — Why the dilution could not be measured. Absent when it was.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


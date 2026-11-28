# SwingTriggerEvaluation

How a Market swing trigger was evaluated at a valuation point.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fired** | **bool** | Required | Whether the net cashflow was in the trigger&#39;s direction and above its threshold. |
| **threshold** | **float** | Required | The trigger&#39;s threshold. |
| **metric** | **str** | Required | What the threshold measured: NetCashflowAbsolute, NetCashflowPctOfNav or DilutionOfNav. |
| **measure** | **float** | Optional | For a DilutionOfNav trigger in the net cashflow&#39;s direction, the dilution of NAV measured, as a percentage of the previous valuation point&#39;s NAV. Absent when it could not be measured, for a trigger against the flow&#39;s direction, and for the other metrics, whose measure is the audit&#39;s netCashflow or netCashflowPctOfNav. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SwingTriggerEvaluation import SwingTriggerEvaluation

instance = SwingTriggerEvaluation(
    fired=True,  # required — Whether the net cashflow was in the trigger&#39;s direction and above its threshold.
    threshold=0.0,  # required — The trigger&#39;s threshold.
    metric="...",  # required — What the threshold measured: NetCashflowAbsolute, NetCashflowPctOfNav or DilutionOfNav.
    measure=0.0  # optional — For a DilutionOfNav trigger in the net cashflow&#39;s direction, the dilution of NAV measured, as a percentage of the previous valuation point&#39;s NAV. Absent when it could not be measured, for a trigger against the flow&#39;s direction, and for the other metrics, whose measure is the audit&#39;s netCashflow or netCashflowPctOfNav.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


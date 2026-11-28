# SwingSpreadApplied

The stored spread applied to a share class's baseline price and the tier it came from.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **bps** | **float** | Required | The spread applied, in basis points. |
| **tier_matched** | [SwingSpreadTierBounds](SwingSpreadTierBounds.md) | Required | *No description available.* |
| **measure** | **float** | Optional | For a DilutionOfNav basis, the dilution of NAV the tier was matched on, as a percentage of the previous valuation point&#39;s NAV. Absent for the other bases, whose measure is the audit&#39;s netCashflow or netCashflowPctOfNav, and when an override fell back to the first tier because the dilution could not be measured. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SwingSpreadApplied import SwingSpreadApplied

instance = SwingSpreadApplied(
    bps=0.0,  # required — The spread applied, in basis points.
    tier_matched=SwingSpreadTierBounds(...),  # required
    measure=0.0  # optional — For a DilutionOfNav basis, the dilution of NAV the tier was matched on, as a percentage of the previous valuation point&#39;s NAV. Absent for the other bases, whose measure is the audit&#39;s netCashflow or netCashflowPctOfNav, and when an override fell back to the first tier because the dilution could not be measured.
)
```

- [SwingSpreadTierBounds](SwingSpreadTierBounds.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


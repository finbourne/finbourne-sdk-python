# NextPeriodApportionmentMember

One share class's factor, with the opening NAV and dealing it comes from where its method splits by them.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **share_class_short_code** | **str** | Required | The short code of the share class. |
| **opening_nav** | **float** | Optional | The share class&#39;s NAV at the valuation point, which opens the next period. Absent where the method does not split by it. |
| **dealing** | **float** | Optional | The share class&#39;s net dealing booked in the next period when the factors were recalculated: subscriptions, redemptions, switches and distribution reinvestments. Absent where the method does not split by it. |
| **base_value** | **float** | Optional | The value the factor is the share class&#39;s part of: for prior NAV plus dealing, the opening NAV plus the dealing. Absent for a method that sets the factor directly. |
| **factor** | **float** | Required | The share class&#39;s part of the next period&#39;s income for withholding tax. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.NextPeriodApportionmentMember import NextPeriodApportionmentMember

instance = NextPeriodApportionmentMember(
    share_class_short_code="...",  # required — The short code of the share class.
    opening_nav=0.0,  # optional — The share class&#39;s NAV at the valuation point, which opens the next period. Absent where the method does not split by it.
    dealing=0.0,  # optional — The share class&#39;s net dealing booked in the next period when the factors were recalculated: subscriptions, redemptions, switches and distribution reinvestments. Absent where the method does not split by it.
    base_value=0.0,  # optional — The value the factor is the share class&#39;s part of: for prior NAV plus dealing, the opening NAV plus the dealing. Absent for a method that sets the factor directly.
    factor=0.0  # required — The share class&#39;s part of the next period&#39;s income for withholding tax.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


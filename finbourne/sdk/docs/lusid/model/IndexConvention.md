# IndexConvention

A set of conventions that describe the conventions for calculation of payments made on rates interbank lending and similar.  Based on ISDA 2006 conventions and similar documentation. Please see the knowledge base for further documentation.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fixing_reference** | **str** | Required | The reference rate name for fixings. |
| **publication_day_lag** | **int** | Required | Number of days between spot and publication of the rate. |
| **payment_tenor** | **str** | Required | The tenor of the payment. For an OIS index this is always 1 day. For other indices, e.g. LIBOR it will have a variable tenor typically between 1 day and 1 year.    For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) |
| **day_count_convention** | **str** | Required | when calculating the fraction of a year between two dates, what convention is used to represent the number of days in a year  and difference between them.  For more information on day counts, see [Day count conventions supported by LUSID](https://support.lusid.com/docs/day-count-conventions-supported-by-lusid)                Supported string (enumeration) values are: [Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365]. |
| **currency** | **str** | Required | Currency of the index convention. |
| **index_name** | **str** | Optional | The name of the index for which this represents the conventions of.  For instance, \&quot;SOFR\&quot;, \&quot;LIBOR\&quot;, \&quot;EURIBOR\&quot;, etc.  Defaults to \&quot;INDEX\&quot; if not specified. |
| **swap_fixed_leg_payment_tenor** | **str** | Optional | For a swap-rate (CMS) index, such as EURIBOR ICE Swap Rate, the payment tenor of the fixed leg of the swap  whose par rate the index quotes, e.g. \&quot;1Y\&quot;. When both this and SwapFixedLegDayCountConvention are set, unfixed  fixings of the index are projected as the forward par swap rate of PaymentTenor, rather than as a simple forward  rate over PaymentTenor. Optional: omit for any other index.  Defaults to null - not a swap-rate index - when not supplied.                For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) |
| **swap_fixed_leg_day_count_convention** | **str** | Optional | For a swap-rate (CMS) index, the day count convention of the fixed leg of the swap whose par rate the index  quotes, e.g. \&quot;ThirtyE360Isda\&quot;. See SwapFixedLegPaymentTenor. Optional: omit for any other index.  Defaults to null - not a swap-rate index - when not supplied.                Supported string (enumeration) values are: [Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365, ActActAFB, Act365Cad, ThirtyActIsda, Thirty365Isda, ThirtyEActIsda, ThirtyE360Isda, ThirtyE365Isda, ThirtyU360EOM]. |
| **scope** | **str** | Optional | The scope used when updating or inserting the convention. |
| **code** | **str** | Optional | The code of the convention. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.IndexConvention import IndexConvention

instance = IndexConvention(
    fixing_reference="...",  # required — The reference rate name for fixings.
    publication_day_lag=0,  # required — Number of days between spot and publication of the rate.
    payment_tenor="...",  # required — The tenor of the payment. For an OIS index this is always 1 day. For other indices, e.g. LIBOR it will have a variable tenor typically between 1 day and 1 year.    For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid)
    day_count_convention="...",  # required — when calculating the fraction of a year between two dates, what convention is used to represent the number of days in a year  and difference between them.  For more information on day counts, see [Day count conventions supported by LUSID](https://support.lusid.com/docs/day-count-conventions-supported-by-lusid)                Supported string (enumeration) values are: [Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365].
    currency="...",  # required — Currency of the index convention.
    index_name="...",  # optional — The name of the index for which this represents the conventions of.  For instance, \&quot;SOFR\&quot;, \&quot;LIBOR\&quot;, \&quot;EURIBOR\&quot;, etc.  Defaults to \&quot;INDEX\&quot; if not specified.
    swap_fixed_leg_payment_tenor="...",  # optional — For a swap-rate (CMS) index, such as EURIBOR ICE Swap Rate, the payment tenor of the fixed leg of the swap  whose par rate the index quotes, e.g. \&quot;1Y\&quot;. When both this and SwapFixedLegDayCountConvention are set, unfixed  fixings of the index are projected as the forward par swap rate of PaymentTenor, rather than as a simple forward  rate over PaymentTenor. Optional: omit for any other index.  Defaults to null - not a swap-rate index - when not supplied.                For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid)
    swap_fixed_leg_day_count_convention="...",  # optional — For a swap-rate (CMS) index, the day count convention of the fixed leg of the swap whose par rate the index  quotes, e.g. \&quot;ThirtyE360Isda\&quot;. See SwapFixedLegPaymentTenor. Optional: omit for any other index.  Defaults to null - not a swap-rate index - when not supplied.                Supported string (enumeration) values are: [Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365, ActActAFB, Act365Cad, ThirtyActIsda, Thirty365Isda, ThirtyEActIsda, ThirtyE360Isda, ThirtyE365Isda, ThirtyU360EOM].
    scope="...",  # optional — The scope used when updating or inserting the convention.
    code="..."  # optional — The code of the convention.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


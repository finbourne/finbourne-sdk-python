# LiquidityScheduleRow

How fast the holdings a row matches can be sold or redeemed under a scenario. Rows are read in order and only  the first row that matches a holding applies to it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **code** | **str** | Required | The code of the row, unique within the schedule. Reported as the rule on each holding the row matches. |
| **instrument_filter** | **str** | Optional | A filter in the language of a price shift&#39;s filter, read against each valuation row; scope and identifiers[...] are not supported. The row may also be read directly with AddressKeys[...], for example AddressKeys[CustodianAccount/CustodianAccountId/Code]. When omitted the row matches every holding. |
| **frequency** | **str** | Optional | How often the holding can be sold or redeemed, as a positive tenor such as &#39;1M&#39; or &#39;1BD&#39;, where BD counts weekdays. |
| **notice** | **str** | Optional | The notice needed before a window, as a positive tenor. Omit for no notice. |
| **settlement** | **str** | Optional | The time from a window to cash, as a positive tenor. Omit for cash on the window date. |
| **fraction_per_window** | **float** | Optional | The share of the holding&#39;s value that can leave in one window, above 0 and up to 1. |
| **suspended_for** | **str** | Optional | No window opens before the effective date plus this positive tenor. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.LiquidityScheduleRow import LiquidityScheduleRow

instance = LiquidityScheduleRow(
    code="...",  # required — The code of the row, unique within the schedule. Reported as the rule on each holding the row matches.
    instrument_filter="...",  # optional — A filter in the language of a price shift&#39;s filter, read against each valuation row; scope and identifiers[...] are not supported. The row may also be read directly with AddressKeys[...], for example AddressKeys[CustodianAccount/CustodianAccountId/Code]. When omitted the row matches every holding.
    frequency="...",  # optional — How often the holding can be sold or redeemed, as a positive tenor such as &#39;1M&#39; or &#39;1BD&#39;, where BD counts weekdays.
    notice="...",  # optional — The notice needed before a window, as a positive tenor. Omit for no notice.
    settlement="...",  # optional — The time from a window to cash, as a positive tenor. Omit for cash on the window date.
    fraction_per_window=0.0,  # optional — The share of the holding&#39;s value that can leave in one window, above 0 and up to 1.
    suspended_for="..."  # optional — No window opens before the effective date plus this positive tenor.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


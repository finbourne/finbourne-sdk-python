# ReturnsEntity

Returns entity, used for configuring the calculation of aggregated returns.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **recipe_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **recipe_entity** | **str** | Optional | Entity a recipe is retrieved from for use in the aggregated returns calculation. Either RecipeId or RecipeEntity must be specified. Available values: Portfolio, PortfolioGroup, ABOR. |
| **fee_handling** | **str** | Optional | Configures how fees are handled in the aggregated returns calculation. Available values: Net, Gross. |
| **flow_handling** | **str** | Optional | How a day&#39;s flows count in the base its calculated return is measured against. EndOfDay, which is the default when unset: the base is the net opening market value, so a flow booked during the day is not in it. BeginningOfDay: the base is the net opening market value plus the day&#39;s net flow. Available values: BeginningOfDay, EndOfDay. |
| **business_calendar** | **str** | Optional | The calendar that picks the business days Volatility is measured over, named by its code among the standard holiday calendars or as scope/code. The return of a day that is not a business day is linked into the next business day. When unset, the business days are Monday to Friday. It is also the calendar FX rates and prices are read with, which matters where a recipe rule looks back in business days. For those reads it must be in the recipe&#39;s calendar scope, which is the standard holiday calendars when the recipe names none. There is a row for every calendar day whatever the calendar. A portfolio group uses the calendar of its own Returns entity, the one the request names. |
| **handle_flow_discrepancy** | **str** | Optional | Configures handling for the case where net flows do not match the sum of tagged flows. Available values: TreatAsFlow, TreatAsGainloss, Error. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ReturnsEntity import ReturnsEntity

instance = ReturnsEntity(
    id=ResourceId(...),  # required
    recipe_id=ResourceId(...),  # optional
    recipe_entity="...",  # optional — Entity a recipe is retrieved from for use in the aggregated returns calculation. Either RecipeId or RecipeEntity must be specified. Available values: Portfolio, PortfolioGroup, ABOR.
    fee_handling="...",  # optional — Configures how fees are handled in the aggregated returns calculation. Available values: Net, Gross.
    flow_handling="...",  # optional — How a day&#39;s flows count in the base its calculated return is measured against. EndOfDay, which is the default when unset: the base is the net opening market value, so a flow booked during the day is not in it. BeginningOfDay: the base is the net opening market value plus the day&#39;s net flow. Available values: BeginningOfDay, EndOfDay.
    business_calendar="...",  # optional — The calendar that picks the business days Volatility is measured over, named by its code among the standard holiday calendars or as scope/code. The return of a day that is not a business day is linked into the next business day. When unset, the business days are Monday to Friday. It is also the calendar FX rates and prices are read with, which matters where a recipe rule looks back in business days. For those reads it must be in the recipe&#39;s calendar scope, which is the standard holiday calendars when the recipe names none. There is a row for every calendar day whatever the calendar. A portfolio group uses the calendar of its own Returns entity, the one the request names.
    handle_flow_discrepancy="..."  # optional — Configures handling for the case where net flows do not match the sum of tagged flows. Available values: TreatAsFlow, TreatAsGainloss, Error.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


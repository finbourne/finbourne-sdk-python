# FundIdList

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **values** | [List[ResourceId]](ResourceId.md) | Required | *No description available.* |
| **nav_type_codes_hint** | **List[str]** | Optional | The NAV type codes this list nominates, in priority order; entries may contain &#39;*&#39; wildcards.  For each entry that names no NAV type of its own, the first matching code the fund defines is  picked. An empty hint picks the fund&#39;s primary (official) NAV type; when nothing matches,  NavTypeFallback decides. Optional. |
| **entry_nav_type_codes** | **List[str]** | Optional | The NAV type code each entry of Values runs on, by position, so the same fund can appear more than  once with different NAV types. An empty string leaves that entry to NavTypeCodesHint. Each other  code must be one the fund defines. Optional; when given it must have one element per entry of Values. |
| **nav_type_fallback** | **str** | Optional | Available values: Primary, Exclude. |
| **reference_list_type** | **str** | Required | The reference list values. Available values: PortfolioGroupIdList, PortfolioIdList, AddressKeyList, StringList, InstrumentList, DecimalList, PropertyList, FundIdList, FilteredFundIdList, FilteredPortfolioIdList, StringMapList. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FundIdList import FundIdList

instance = FundIdList(
    values=[],  # required
    nav_type_codes_hint=,  # optional — The NAV type codes this list nominates, in priority order; entries may contain &#39;*&#39; wildcards.  For each entry that names no NAV type of its own, the first matching code the fund defines is  picked. An empty hint picks the fund&#39;s primary (official) NAV type; when nothing matches,  NavTypeFallback decides. Optional.
    entry_nav_type_codes=,  # optional — The NAV type code each entry of Values runs on, by position, so the same fund can appear more than  once with different NAV types. An empty string leaves that entry to NavTypeCodesHint. Each other  code must be one the fund defines. Optional; when given it must have one element per entry of Values.
    nav_type_fallback="...",  # optional — Available values: Primary, Exclude.
    reference_list_type="..."  # required — The reference list values. Available values: PortfolioGroupIdList, PortfolioIdList, AddressKeyList, StringList, InstrumentList, DecimalList, PropertyList, FundIdList, FilteredFundIdList, FilteredPortfolioIdList, StringMapList.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


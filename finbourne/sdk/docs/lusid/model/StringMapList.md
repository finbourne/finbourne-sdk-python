# StringMapList

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **values** | [List[StringMapPair]](StringMapPair.md) | Required | The source-to-target string mappings in the list, returned in the order they were upserted. Each sourceValue must be unique (case-sensitive). |
| **reference_list_type** | **str** | Required | The reference list values. Available values: PortfolioGroupIdList, PortfolioIdList, AddressKeyList, StringList, InstrumentList, DecimalList, PropertyList, FundIdList, FilteredFundIdList, FilteredPortfolioIdList, StringMapList. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.StringMapList import StringMapList

instance = StringMapList(
    values=[],  # required — The source-to-target string mappings in the list, returned in the order they were upserted. Each sourceValue must be unique (case-sensitive).
    reference_list_type="..."  # required — The reference list values. Available values: PortfolioGroupIdList, PortfolioIdList, AddressKeyList, StringList, InstrumentList, DecimalList, PropertyList, FundIdList, FilteredFundIdList, FilteredPortfolioIdList, StringMapList.
)
```


## Related Models

- [StringMapPair](StringMapPair.md) — used in `values`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


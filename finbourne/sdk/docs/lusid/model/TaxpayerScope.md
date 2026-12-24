# TaxpayerScope

One taxpayer, and the options of the loss deferral rule that apply to it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. |
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **display_name** | **str** | Required | The name of the taxpayer. Filterable. |
| **description** | **str** | Optional | A description of the taxpayer. Optional. Filterable. |
| **window_days_before** | **int** | Required | The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. |
| **window_days_after** | **int** | Required | The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. |
| **in_scope_instrument_types** | **List[str]** | Required | The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime. |
| **exception_only_instrument_types** | **List[str]** | Required | The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes. |
| **include_digital_assets** | **bool** | Required | Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified. |
| **tax_year_end** | [TaxpayerScopeTaxYearEnd](TaxpayerScopeTaxYearEnd.md) | Required | *No description available.* |
| **equivalence_group_dataset_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxpayerScope import TaxpayerScope

instance = TaxpayerScope(
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime.
    id=ResourceId(...),  # required
    display_name="...",  # required — The name of the taxpayer. Filterable.
    description="...",  # optional — A description of the taxpayer. Optional. Filterable.
    window_days_before=0,  # required — The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified.
    window_days_after=0,  # required — The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified.
    in_scope_instrument_types=,  # required — The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime.
    exception_only_instrument_types=,  # required — The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes.
    include_digital_assets=True,  # required — Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified.
    tax_year_end=TaxpayerScopeTaxYearEnd(...),  # required
    equivalence_group_dataset_id=ResourceId(...),  # optional
    version=Version(...),  # optional
    links=[]  # optional
)
```

- [ResourceId](ResourceId.md)
- [TaxpayerScopeTaxYearEnd](TaxpayerScopeTaxYearEnd.md)
- [ResourceId](ResourceId.md)
- [Version](Version.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# UpsertTaxpayerScopeRequest

The request used to create a Taxpayer Scope, or to replace all of its options from an effective datetime.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **display_name** | **str** | Required | The name of the taxpayer. Filterable. |
| **description** | **str** | Optional | A description of the taxpayer. Optional. Filterable. |
| **window_days_before** | **int** | Optional | The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. |
| **window_days_after** | **int** | Optional | The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. |
| **in_scope_instrument_types** | **List[str]** | Optional | The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime. |
| **exception_only_instrument_types** | **List[str]** | Optional | The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes. |
| **include_digital_assets** | **bool** | Optional | Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified. |
| **tax_year_end** | [TaxpayerScopeTaxYearEnd](TaxpayerScopeTaxYearEnd.md) | Optional | *No description available.* |
| **equivalence_group_dataset_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **effective_at** | **datetime** | Optional | The effective datetime from which the options apply. Defaults to the current LUSID system datetime if not specified. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.UpsertTaxpayerScopeRequest import UpsertTaxpayerScopeRequest

instance = UpsertTaxpayerScopeRequest(
    display_name="...",  # required — The name of the taxpayer. Filterable.
    description="...",  # optional — A description of the taxpayer. Optional. Filterable.
    window_days_before=0,  # optional — The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified.
    window_days_after=0,  # optional — The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified.
    in_scope_instrument_types=,  # optional — The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime.
    exception_only_instrument_types=,  # optional — The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes.
    include_digital_assets=True,  # optional — Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified.
    tax_year_end=TaxpayerScopeTaxYearEnd(...),  # optional
    equivalence_group_dataset_id=ResourceId(...),  # optional
    effective_at=datetime.now()  # optional — The effective datetime from which the options apply. Defaults to the current LUSID system datetime if not specified.
)
```

- [TaxpayerScopeTaxYearEnd](TaxpayerScopeTaxYearEnd.md)
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


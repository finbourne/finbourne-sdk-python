# WithholdingTaxDeMinimisCutOff

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **relational_dataset_definition_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **portfolio** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **tax_market** | **str** | Optional | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. |
| **instrument_type** | **str** | Optional | The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type. |
| **effective_at** | **datetime** | Required | The effective datetime from which the cut-off applies. |
| **cut_off_amount** | **float** | Required | The cut-off amount, in the cut-off&#39;s base currency. A withholding tax reclaim claim is de minimis when its outstanding amount, in the base currency of its portfolio at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. |
| **effective_at_entered** | **str** | Required | The effectiveAt datetime as entered when the DataPoint was created. |
| **data_point_version** | [DataPointVersion](DataPointVersion.md) | Optional | *No description available.* |
| **base_currency** | **str** | Required | The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxDeMinimisCutOff import WithholdingTaxDeMinimisCutOff

instance = WithholdingTaxDeMinimisCutOff(
    relational_dataset_definition_id=ResourceId(...),  # required
    portfolio=ResourceId(...),  # optional
    tax_market="...",  # optional — The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market.
    instrument_type="...",  # optional — The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type.
    effective_at=datetime.now(),  # required — The effective datetime from which the cut-off applies.
    cut_off_amount=0.0,  # required — The cut-off amount, in the cut-off&#39;s base currency. A withholding tax reclaim claim is de minimis when its outstanding amount, in the base currency of its portfolio at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis.
    effective_at_entered="...",  # required — The effectiveAt datetime as entered when the DataPoint was created.
    data_point_version=DataPointVersion(...),  # optional
    base_currency="..."  # required — The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [DataPointVersion](DataPointVersion.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


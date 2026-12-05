# DeleteWithholdingTaxDeMinimisCutOffRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **tax_market** | **str** | Optional | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. |
| **instrument_type** | **str** | Optional | The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type. |
| **effective_at** | **str** | Required | The effective datetime or cut label from which the cut-off applies. With the portfolio, the tax market, the instrument type and the base currency it identifies the cut-off: a later effectiveAt for the same portfolio, tax market, instrument type and base currency supersedes it from then on. |
| **base_currency** | **str** | Required | The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.DeleteWithholdingTaxDeMinimisCutOffRequest import DeleteWithholdingTaxDeMinimisCutOffRequest

instance = DeleteWithholdingTaxDeMinimisCutOffRequest(
    portfolio=ResourceId(...),  # optional
    tax_market="...",  # optional — The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market.
    instrument_type="...",  # optional — The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type.
    effective_at="...",  # required — The effective datetime or cut label from which the cut-off applies. With the portfolio, the tax market, the instrument type and the base currency it identifies the cut-off: a later effectiveAt for the same portfolio, tax market, instrument type and base currency supersedes it from then on.
    base_currency="..."  # required — The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


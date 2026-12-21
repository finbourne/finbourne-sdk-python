# ValuationPointSettlementActivityQueryParameters

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **start** | [DateOrDiaryEntry](DateOrDiaryEntry.md) | Optional | *No description available.* |
| **end** | [DateOrDiaryEntry](DateOrDiaryEntry.md) | Required | *No description available.* |
| **variant** | **str** | Optional | The variant of the end valuation point, which can only be given when it is an Estimate. |
| **filter** | **str** | Optional | Expression to filter the results. Every field returned can be filtered on, as can every property asked for, for example \&quot;settlementActivity.activityBasis eq &#39;Instruction&#39;\&quot;. |
| **transaction_property_keys** | **List[str]** | Optional | Property keys from the &#39;Transaction&#39; domain to decorate onto each row&#39;s transaction. |
| **settlement_instruction_property_keys** | **List[str]** | Optional | Property keys from the &#39;SettlementInstruction&#39; domain to decorate onto each row&#39;s settlement instruction. |
| **custodian_account_property_keys** | **List[str]** | Optional | Property keys from the &#39;CustodianAccount&#39; domain to decorate onto each row&#39;s custodian account. |
| **instrument_property_keys** | **List[str]** | Optional | Property keys from the &#39;Instrument&#39; domain to decorate onto each row, for the instrument it settles. |
| **portfolio_property_keys** | **List[str]** | Optional | Property keys from the &#39;Portfolio&#39; domain to decorate onto each row, for its portfolio. |
| **limit** | **int** | Optional | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. |
| **page** | **str** | Optional | The pagination token to use to continue listing settlement activity from a previous call. The other fields must be as they were in that call. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ValuationPointSettlementActivityQueryParameters import ValuationPointSettlementActivityQueryParameters

instance = ValuationPointSettlementActivityQueryParameters(
    start=DateOrDiaryEntry(...),  # optional
    end=DateOrDiaryEntry(...),  # required
    variant="...",  # optional — The variant of the end valuation point, which can only be given when it is an Estimate.
    filter="...",  # optional — Expression to filter the results. Every field returned can be filtered on, as can every property asked for, for example \&quot;settlementActivity.activityBasis eq &#39;Instruction&#39;\&quot;.
    transaction_property_keys=,  # optional — Property keys from the &#39;Transaction&#39; domain to decorate onto each row&#39;s transaction.
    settlement_instruction_property_keys=,  # optional — Property keys from the &#39;SettlementInstruction&#39; domain to decorate onto each row&#39;s settlement instruction.
    custodian_account_property_keys=,  # optional — Property keys from the &#39;CustodianAccount&#39; domain to decorate onto each row&#39;s custodian account.
    instrument_property_keys=,  # optional — Property keys from the &#39;Instrument&#39; domain to decorate onto each row, for the instrument it settles.
    portfolio_property_keys=,  # optional — Property keys from the &#39;Portfolio&#39; domain to decorate onto each row, for its portfolio.
    limit=0,  # optional — When paginating, limit the number of returned results to this many. Defaults to 100 if not specified.
    page="..."  # optional — The pagination token to use to continue listing settlement activity from a previous call. The other fields must be as they were in that call.
)
```


## Related Models

- [DateOrDiaryEntry](DateOrDiaryEntry.md)
- [DateOrDiaryEntry](DateOrDiaryEntry.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


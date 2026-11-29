# RegistryLine

A line of a portfolio's registry: a partner register line with the fields of a holding row and its capital  balances. Registry lines are never holdings, so a line here is absent from the portfolio's holdings.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **instrument_scope** | **str** | Optional | The scope in which the line&#39;s capital-interest instrument is in. |
| **instrument_uid** | **str** | Required | The unique Lusid Instrument Id (LUID) of the capital-interest instrument of the line. |
| **sub_holding_keys** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The sub-holding properties which identify the holding. Each property will be from the &#39;Transaction&#39; domain. These are configured on a transaction portfolio. |
| **properties** | [Dict[str, ModelProperty]](ModelProperty.md) | Optional | The properties which have been requested to be decorated onto the line. These will be from the &#39;Instrument&#39; or &#39;Holding&#39; domain; the capital balances are available as &#39;Holding/system&#39; properties when requested by key. |
| **holding_type** | **str** | Required | The code for the type of the holding e.g. P, B, C, R, F etc. |
| **holding_type_name** | **str** | Optional | The decoded type of the holding e.g. Position, Balance, CashCommitment, Receivable, ForwardFX etc. |
| **units** | **float** | Required | The number of units of the line, one per open line. |
| **settled_units** | **float** | Required | The number of settled units of the line. |
| **cost** | [CurrencyAndAmount](CurrencyAndAmount.md) | Required | *No description available.* |
| **cost_portfolio_ccy** | [CurrencyAndAmount](CurrencyAndAmount.md) | Required | *No description available.* |
| **currency** | **str** | Optional | The commitment currency of the line. |
| **holding_id** | **int** | Optional | A single identifier for the line within the portfolio, constructed from the LusidInstrumentId, sub-holding keys and currency. |
| **investor_record_id** | **str** | Required | The identifier of the investor record the line belongs to, as the partners register serves it: the value of its Instrument/default/FundEntityId property when it has one, otherwise the InvestorEntityId its CapitalInterest declares when that is a single value, otherwise its LUSID instrument id. An InvestorEntityId in the &#39;idTypeScope/idTypeCode/value&#39; form is served as the LUSID instrument id until the partner routes accept that form. |
| **commitment_line_id** | **str** | Required | The identifier of the commitment (register) line, as its capital-interest instrument declares it. |
| **committed** | **float** | Required | The committed capital, in the commitment currency. |
| **uncalled_commitment** | **float** | Required | The commitment not yet called, in the commitment currency. |
| **paid_in** | **float** | Required | The capital paid in, in the commitment currency. |
| **returned** | **float** | Required | The capital returned, in the commitment currency. |
| **recallable** | **float** | Required | The returned capital that may be recalled, in the commitment currency. |
| **unfunded** | **float** | Required | The unfunded commitment: the uncalled commitment plus the recallable capital, in the commitment currency. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RegistryLine import RegistryLine

instance = RegistryLine(
    portfolio_id=ResourceId(...),  # required
    instrument_scope="...",  # optional — The scope in which the line&#39;s capital-interest instrument is in.
    instrument_uid="...",  # required — The unique Lusid Instrument Id (LUID) of the capital-interest instrument of the line.
    sub_holding_keys=PerpetualProperty(...),  # optional — The sub-holding properties which identify the holding. Each property will be from the &#39;Transaction&#39; domain. These are configured on a transaction portfolio.
    properties=ModelProperty(...),  # optional — The properties which have been requested to be decorated onto the line. These will be from the &#39;Instrument&#39; or &#39;Holding&#39; domain; the capital balances are available as &#39;Holding/system&#39; properties when requested by key.
    holding_type="...",  # required — The code for the type of the holding e.g. P, B, C, R, F etc.
    holding_type_name="...",  # optional — The decoded type of the holding e.g. Position, Balance, CashCommitment, Receivable, ForwardFX etc.
    units=0.0,  # required — The number of units of the line, one per open line.
    settled_units=0.0,  # required — The number of settled units of the line.
    cost=CurrencyAndAmount(...),  # required
    cost_portfolio_ccy=CurrencyAndAmount(...),  # required
    currency="...",  # optional — The commitment currency of the line.
    holding_id=0,  # optional — A single identifier for the line within the portfolio, constructed from the LusidInstrumentId, sub-holding keys and currency.
    investor_record_id="...",  # required — The identifier of the investor record the line belongs to, as the partners register serves it: the value of its Instrument/default/FundEntityId property when it has one, otherwise the InvestorEntityId its CapitalInterest declares when that is a single value, otherwise its LUSID instrument id. An InvestorEntityId in the &#39;idTypeScope/idTypeCode/value&#39; form is served as the LUSID instrument id until the partner routes accept that form.
    commitment_line_id="...",  # required — The identifier of the commitment (register) line, as its capital-interest instrument declares it.
    committed=0.0,  # required — The committed capital, in the commitment currency.
    uncalled_commitment=0.0,  # required — The commitment not yet called, in the commitment currency.
    paid_in=0.0,  # required — The capital paid in, in the commitment currency.
    returned=0.0,  # required — The capital returned, in the commitment currency.
    recallable=0.0,  # required — The returned capital that may be recalled, in the commitment currency.
    unfunded=0.0  # required — The unfunded commitment: the uncalled commitment plus the recallable capital, in the commitment currency.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [PerpetualProperty](PerpetualProperty.md) — used in `sub_holding_keys`
- [ModelProperty](ModelProperty.md) — used in `properties`
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


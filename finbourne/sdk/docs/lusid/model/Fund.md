# Fund

A Fund entity.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. |
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **display_name** | **str** | Optional | The name of the Fund. |
| **description** | **str** | Optional | A description for the Fund. |
| **base_currency** | **str** | Optional | The base currency of the Fund in ISO 4217 currency code format. All portfolios must be of a matching base currency. |
| **investor_structure** | **str** | Required | The Investor structure to be used by the Fund. Available values: NonUnitised, Classes. |
| **portfolio_ids** | [List[PortfolioEntityIdWithDetails]](PortfolioEntityIdWithDetails.md) | Optional | A list of the portfolios on the fund, which are part of the Fund. Note: These must all have the same base currency, which must also match the Fund Base Currency. |
| **fund_configuration_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **short_code** | **str** | Optional | A short code for the Fund. A fund structure tags journal entry lines with the short code of the member they originated from, so it should be unique across the funds of one structure. Optional. |
| **abor_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **share_class_instruments** | [List[InstrumentResolutionDetail]](InstrumentResolutionDetail.md) | Optional | Details the user-provided instrument identifiers and the instrument resolved from them. These would be decommissioned in favour of the new AllocationGroups and ShareClasses structures. |
| **type** | **str** | Optional | The kind of vehicle the fund is, one of the values of the system/fundVehicleType data type. Master and Feeder are deprecated: the structural role of a fund now lives on its fund structure node, and a fund with either type cannot be a member of a fund structure. Available values: Standalone, Master, Feeder, SPV, AIV, TaxBlocker, CarryVehicle, SponsorCommitmentVehicle, CoInvestVehicle, GPInterestHolder, SMA, CTA. |
| **tax_transparency** | **str** | Optional | Whether the Fund is looked through for tax: Transparent passes its income and gains to its holders as their own, Opaque is taxed in its own right. Optional; if not set, a TaxBlocker is Opaque and a CarryVehicle or GPInterestHolder is Transparent. A fund structure requires it on every SPV and AIV member. Available values: Transparent, Opaque. |
| **inception_date** | **datetime** | Required | Inception date of the Fund |
| **decimal_places** | **int** | Optional | Number of decimal places for reporting |
| **share_class_closure_tolerance** | **float** | Optional | The largest residual NAV, as an absolute amount in the Fund&#39;s base currency, that a share class redeemed to zero units in issue has written off to the Fund automatically at the valuation point where it reaches zero units. The residual is compared after rounding to the base currency&#39;s minor unit, half away from zero, so a tolerance of zero still writes off a residual that rounds to nothing in that currency and keeps one of half a minor unit or more. A residual above the tolerance stays on the class and the valuation point carries a diagnostic. Cannot be negative. Optional; defaults to 10. |
| **year_end_date** | [DayMonth](DayMonth.md) | Optional | *No description available.* |
| **primary_nav_type** | [NavType](NavType.md) | Optional | *No description available.* |
| **additional_nav_types** | [List[NavType]](NavType.md) | Optional | The definitions for any additional NAVs on the Fund. |
| **properties** | [Dict[str, ModelProperty]](ModelProperty.md) | Optional | A set of properties for the Fund. |
| **create_instrument** | **bool** | Optional | Whether to master an instrument upon fund creation. For unitised funds (Classes, Series, or Partners), an instrument is mastered per share class. A share class that supplies no ClientInternal identifier gets one of {FundScope}:{Code}:{ShareClassShortCode}. For non-unitised funds, a single instrument is mastered for the fund itself, with a ClientInternal identifier of {FundScope}:{Code}. Defaults to false. |
| **instrument_scope** | **str** | Optional | The scope in which instruments are mastered when CreateInstrument is true. For non-unitised funds the fund scope also forms part of the fund instrument&#39;s ClientInternal identifier: {FundScope}:{Code}. Defaults to the default instrument scope. Legacy share class instruments are resolved via ShareClassInstrumentScopes instead. |
| **allocation_groups** | [List[AllocationGroup]](AllocationGroup.md) | Optional | An optional list of Allocation Group definitions for the Fund. |
| **share_classes** | [List[ShareClass]](ShareClass.md) | Optional | An optional list of Share Class definitions for the Fund. |
| **fund_instrument** | [FundInstrument](FundInstrument.md) | Optional | *No description available.* |
| **pricing_methodology** | [PricingMethodology](PricingMethodology.md) | Optional | *No description available.* |
| **reporting_prices** | [List[ReportingPrice]](ReportingPrice.md) | Optional | Share class prices the Fund publishes at each valuation point under labels of its own, alongside the dealing price, for example a mid price for performance reporting. Optional. Each source other than Mid must be published by the valuation recipe of every active NAV type. Labels must be unique and cannot be dealingPrice, dealingBid or dealingOffer. Patch the list whole at /reportingPrices. |
| **dealing_estimates** | [DealingEstimates](DealingEstimates.md) | Optional | *No description available.* |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **wht_parameters** | [WhtParameters](WhtParameters.md) | Optional | *No description available.* |
| **valuation_template_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **partnership_accounting_portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **time_zone_conventions** | [TimeZoneConventions](TimeZoneConventions.md) | Optional | *No description available.* |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.Fund import Fund

instance = Fund(
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime.
    id=ResourceId(...),  # required
    display_name="...",  # optional — The name of the Fund.
    description="...",  # optional — A description for the Fund.
    base_currency="...",  # optional — The base currency of the Fund in ISO 4217 currency code format. All portfolios must be of a matching base currency.
    investor_structure="...",  # required — The Investor structure to be used by the Fund. Available values: NonUnitised, Classes.
    portfolio_ids=[],  # optional — A list of the portfolios on the fund, which are part of the Fund. Note: These must all have the same base currency, which must also match the Fund Base Currency.
    fund_configuration_id=ResourceId(...),  # optional
    short_code="...",  # optional — A short code for the Fund. A fund structure tags journal entry lines with the short code of the member they originated from, so it should be unique across the funds of one structure. Optional.
    abor_id=ResourceId(...),  # optional
    share_class_instruments=[],  # optional — Details the user-provided instrument identifiers and the instrument resolved from them. These would be decommissioned in favour of the new AllocationGroups and ShareClasses structures.
    type="...",  # optional — The kind of vehicle the fund is, one of the values of the system/fundVehicleType data type. Master and Feeder are deprecated: the structural role of a fund now lives on its fund structure node, and a fund with either type cannot be a member of a fund structure. Available values: Standalone, Master, Feeder, SPV, AIV, TaxBlocker, CarryVehicle, SponsorCommitmentVehicle, CoInvestVehicle, GPInterestHolder, SMA, CTA.
    tax_transparency="...",  # optional — Whether the Fund is looked through for tax: Transparent passes its income and gains to its holders as their own, Opaque is taxed in its own right. Optional; if not set, a TaxBlocker is Opaque and a CarryVehicle or GPInterestHolder is Transparent. A fund structure requires it on every SPV and AIV member. Available values: Transparent, Opaque.
    inception_date=datetime.now(),  # required — Inception date of the Fund
    decimal_places=0,  # optional — Number of decimal places for reporting
    share_class_closure_tolerance=0.0,  # optional — The largest residual NAV, as an absolute amount in the Fund&#39;s base currency, that a share class redeemed to zero units in issue has written off to the Fund automatically at the valuation point where it reaches zero units. The residual is compared after rounding to the base currency&#39;s minor unit, half away from zero, so a tolerance of zero still writes off a residual that rounds to nothing in that currency and keeps one of half a minor unit or more. A residual above the tolerance stays on the class and the valuation point carries a diagnostic. Cannot be negative. Optional; defaults to 10.
    year_end_date=DayMonth(...),  # optional
    primary_nav_type=NavType(...),  # optional
    additional_nav_types=[],  # optional — The definitions for any additional NAVs on the Fund.
    properties=ModelProperty(...),  # optional — A set of properties for the Fund.
    create_instrument=True,  # optional — Whether to master an instrument upon fund creation. For unitised funds (Classes, Series, or Partners), an instrument is mastered per share class. A share class that supplies no ClientInternal identifier gets one of {FundScope}:{Code}:{ShareClassShortCode}. For non-unitised funds, a single instrument is mastered for the fund itself, with a ClientInternal identifier of {FundScope}:{Code}. Defaults to false.
    instrument_scope="...",  # optional — The scope in which instruments are mastered when CreateInstrument is true. For non-unitised funds the fund scope also forms part of the fund instrument&#39;s ClientInternal identifier: {FundScope}:{Code}. Defaults to the default instrument scope. Legacy share class instruments are resolved via ShareClassInstrumentScopes instead.
    allocation_groups=[],  # optional — An optional list of Allocation Group definitions for the Fund.
    share_classes=[],  # optional — An optional list of Share Class definitions for the Fund.
    fund_instrument=FundInstrument(...),  # optional
    pricing_methodology=PricingMethodology(...),  # optional
    reporting_prices=[],  # optional — Share class prices the Fund publishes at each valuation point under labels of its own, alongside the dealing price, for example a mid price for performance reporting. Optional. Each source other than Mid must be published by the valuation recipe of every active NAV type. Labels must be unique and cannot be dealingPrice, dealingBid or dealingOffer. Patch the list whole at /reportingPrices.
    dealing_estimates=DealingEstimates(...),  # optional
    version=Version(...),  # optional
    wht_parameters=WhtParameters(...),  # optional
    valuation_template_id=ResourceId(...),  # optional
    partnership_accounting_portfolio_id=ResourceId(...),  # optional
    time_zone_conventions=TimeZoneConventions(...),  # optional
    links=[]  # optional
)
```

- [ResourceId](ResourceId.md)
- [PortfolioEntityIdWithDetails](PortfolioEntityIdWithDetails.md) — used in `portfolio_ids`
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [InstrumentResolutionDetail](InstrumentResolutionDetail.md) — used in `share_class_instruments`
- [DayMonth](DayMonth.md)
- [NavType](NavType.md)
- [NavType](NavType.md) — used in `additional_nav_types`
- [ModelProperty](ModelProperty.md) — used in `properties`
- [AllocationGroup](AllocationGroup.md) — used in `allocation_groups`
- [ShareClass](ShareClass.md) — used in `share_classes`
- [FundInstrument](FundInstrument.md)
- [PricingMethodology](PricingMethodology.md)
- [ReportingPrice](ReportingPrice.md) — used in `reporting_prices`
- [DealingEstimates](DealingEstimates.md)
- [Version](Version.md)
- [WhtParameters](WhtParameters.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [TimeZoneConventions](TimeZoneConventions.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


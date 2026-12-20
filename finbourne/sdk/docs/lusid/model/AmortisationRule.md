# AmortisationRule

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **name** | **str** | Required | The name of the rule. |
| **description** | **str** | Optional | A description of the rule. |
| **filter** | **str** | Required | The filter for this rule. |
| **amortisation_method** | **str** | Required | The filter for this rule. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. |
| **horizon** | [AmortisationHorizon](AmortisationHorizon.md) | Optional | *No description available.* |
| **amortisation_start_offset_days** | **int** | Optional | The number of calendar days after a tax lot&#39;s settlement date that its amortisation starts, for the holdings this rule applies to. For example, 1 starts amortisation on the day after settlement. It can only be set with an amortisation method that starts from the settlement date (StraightLineSettlementDate or EffectiveYieldSettlementDate), and defaults to 0 if not specified. Only the start moves: a sale still amortises up to its own settlement date. The offset applies to tax lots opened while the rule applies. |
| **premium_amortisation_method** | **str** | Optional | The amortisation method for the tax lots this rule applies to that are held at a premium (cost per unit above par), in place of the amortisation method, which then applies to the rest. A lot bought at par counts with the rest. If not supplied, every tax lot uses the amortisation method. The two methods must both start from the trade date or both start from the settlement date, unless one of them is NoAmortisation. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. |
| **apply_de_minimis_test** | **bool** | Optional | Whether each tax lot opened while this rule applies is tested for a de minimis market discount. A lot bought below par has a de minimis discount where the discount is smaller than the de minimis rate, times the par, times the complete years from the lot&#39;s purchase to the bond&#39;s maturity. Such a lot is treated as having no discount and does not amortise for as long as it is held. The years are counted from the trade date, or from the settlement date under an amortisation method that starts from the settlement date, and a part year is ignored. The test is made once, when the lot is opened, and its result is returned by the valuation key Holding/Diagnostics/Amortisation/DeMinimisStatus. A lot pooled under the average cost accounting method is tested again each time a purchase is added to it. The test is made on bonds and complex bonds with no original issue discount; a lot of a bond issued at a discount is not tested and amortises as usual. Defaults to false if not specified. It can only be set with an amortisation method other than NoAmortisation. |
| **de_minimis_rate** | **float** | Optional | The rate of the de minimis test, as a share of par for each complete year to maturity. For example, 0.0025 is a quarter of one per cent a year. It can only be set where applyDeMinimisTest is true, when it defaults to 0.0025 if not specified, and must be between 0 and 0.01. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AmortisationRule import AmortisationRule

instance = AmortisationRule(
    name="...",  # required — The name of the rule.
    description="...",  # optional — A description of the rule.
    filter="...",  # required — The filter for this rule.
    amortisation_method="...",  # required — The filter for this rule. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate.
    horizon=AmortisationHorizon(...),  # optional
    amortisation_start_offset_days=0,  # optional — The number of calendar days after a tax lot&#39;s settlement date that its amortisation starts, for the holdings this rule applies to. For example, 1 starts amortisation on the day after settlement. It can only be set with an amortisation method that starts from the settlement date (StraightLineSettlementDate or EffectiveYieldSettlementDate), and defaults to 0 if not specified. Only the start moves: a sale still amortises up to its own settlement date. The offset applies to tax lots opened while the rule applies.
    premium_amortisation_method="...",  # optional — The amortisation method for the tax lots this rule applies to that are held at a premium (cost per unit above par), in place of the amortisation method, which then applies to the rest. A lot bought at par counts with the rest. If not supplied, every tax lot uses the amortisation method. The two methods must both start from the trade date or both start from the settlement date, unless one of them is NoAmortisation. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate.
    apply_de_minimis_test=True,  # optional — Whether each tax lot opened while this rule applies is tested for a de minimis market discount. A lot bought below par has a de minimis discount where the discount is smaller than the de minimis rate, times the par, times the complete years from the lot&#39;s purchase to the bond&#39;s maturity. Such a lot is treated as having no discount and does not amortise for as long as it is held. The years are counted from the trade date, or from the settlement date under an amortisation method that starts from the settlement date, and a part year is ignored. The test is made once, when the lot is opened, and its result is returned by the valuation key Holding/Diagnostics/Amortisation/DeMinimisStatus. A lot pooled under the average cost accounting method is tested again each time a purchase is added to it. The test is made on bonds and complex bonds with no original issue discount; a lot of a bond issued at a discount is not tested and amortises as usual. Defaults to false if not specified. It can only be set with an amortisation method other than NoAmortisation.
    de_minimis_rate=0.0  # optional — The rate of the de minimis test, as a share of par for each complete year to maturity. For example, 0.0025 is a quarter of one per cent a year. It can only be set where applyDeMinimisTest is true, when it defaults to 0.0025 if not specified, and must be between 0 and 0.01.
)
```

- [AmortisationHorizon](AmortisationHorizon.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


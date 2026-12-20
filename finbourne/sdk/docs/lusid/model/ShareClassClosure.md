# ShareClassClosure

What became of a share class's residual NAV at a valuation point where it holds no units in issue.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **residual_nav** | **float** | Required | The NAV the share class carried at the valuation point after its dealing, P&amp;L and fees, before any write-off, in the fund currency. |
| **share_class_ccy_residual_nav** | **float** | Required | The residual NAV in the share class currency. The closure tolerance is measured against the fund currency residual, not this one. |
| **status** | **str** | Required | What became of the residual: &#39;WrittenOff&#39; (within the tolerance and moved to the fund, leaving the class at a NAV of zero), &#39;AboveTolerance&#39; (the class keeps it and the valuation point carries a diagnostic), &#39;ClassKeyedBalances&#39; (the class still carries a holding keyed by it other than its own units line at zero, or a fee accrual struck at the valuation point, of at least one minor unit of its currency, so nothing was written off and the valuation point carries a diagnostic naming each), &#39;ResidualAccountNotConfigured&#39; (the NAV type names no share class closure residual account, so the class keeps the residual), or &#39;NoReceivingShareClass&#39; (no share class holding units can take the residual, so the class keeps it and it is written off at the first later valuation point where one can). |
| **residual_account_code** | **str** | Optional | The NAV type&#39;s P&amp;L account both write-off lines post to: one under the class&#39;s key, taking the residual off the class, and one at fund level, giving it to the fund. Absent where the NAV type names none. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ShareClassClosure import ShareClassClosure

instance = ShareClassClosure(
    residual_nav=0.0,  # required — The NAV the share class carried at the valuation point after its dealing, P&amp;L and fees, before any write-off, in the fund currency.
    share_class_ccy_residual_nav=0.0,  # required — The residual NAV in the share class currency. The closure tolerance is measured against the fund currency residual, not this one.
    status="...",  # required — What became of the residual: &#39;WrittenOff&#39; (within the tolerance and moved to the fund, leaving the class at a NAV of zero), &#39;AboveTolerance&#39; (the class keeps it and the valuation point carries a diagnostic), &#39;ClassKeyedBalances&#39; (the class still carries a holding keyed by it other than its own units line at zero, or a fee accrual struck at the valuation point, of at least one minor unit of its currency, so nothing was written off and the valuation point carries a diagnostic naming each), &#39;ResidualAccountNotConfigured&#39; (the NAV type names no share class closure residual account, so the class keeps the residual), or &#39;NoReceivingShareClass&#39; (no share class holding units can take the residual, so the class keeps it and it is written off at the first later valuation point where one can).
    residual_account_code="..."  # optional — The NAV type&#39;s P&amp;L account both write-off lines post to: one under the class&#39;s key, taking the residual off the class, and one at fund level, giving it to the fund. Absent where the NAV type names none.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


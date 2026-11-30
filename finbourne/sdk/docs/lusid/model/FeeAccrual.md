# FeeAccrual

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **effective_at** | **datetime** | Required | The effective date for which the fee accrual has been calculated. |
| **code** | **str** | Required | The code of the fee for which the accrual has been calculated. |
| **name** | **str** | Required | The name of the fee for which the accrual has been calculated. |
| **calculation_base** | **float** | Optional | The basis the annual accrual derives from: the result of evaluating the fee&#39;s calculation base expression, or the configured annual amount for a fixed-amount fee. |
| **amount** | **float** | Optional | The result of applying the fee to the calculation base, and scaled down to a day. |
| **previous_accrual** | **float** | Optional | The previous valuation point&#39;s total accrual. |
| **previous_total_accrual** | **float** | Optional | The previous valuation point&#39;s total accrual. |
| **total_accrual** | **float** | Optional | The sum of the PreviousAccrual and Amount. |
| **cap_period_accrual** | **float** | Optional | The amount accrued so far in the current fee year (from the fee&#39;s AnchorDate), in the fund currency, against which an annual FeeCap is assessed. |
| **fee_cap_applied** | **bool** | Optional | Whether the FeeCap reduced the amount accrued at this valuation point. |
| **fee_floor_applied** | **bool** | Optional | Whether the FeeFloor raised the amount accrued at this valuation point. |
| **is_payable_date** | **bool** | Optional | Whether the valuation point&#39;s window, from the day after the previous valuation point to this one, holds one of the fee&#39;s payable dates, set by its PayableFrequency and AnchorDate and rolled by its BusinessDayConvention. |
| **payable_date** | **datetime** | Optional | The latest payable date of the fee in the valuation point&#39;s window, after business day adjustment. Null when the window holds no payable date. |
| **payable_amount** | **float** | Optional | The accrued balance that became payable at this valuation point: the previous valuation point&#39;s AccruedBalance plus the accrual through the end of the PayableDate, less what the fund&#39;s own transactions tagged with the fee&#39;s code in a Transaction/&lt;fund scope&gt;/FeeCode property deemed payable on or before it. Several payable dates in one window give one combined payable. Never negative: zero when the window holds no payable date, or when the balance due is not positive, as when tagged transactions already deemed more than was due. A share class&#39;s PayableAmount is its share of the fund&#39;s, apportioned by each class&#39;s balance due before deems, so the classes&#39; add up to the fund&#39;s. |
| **accrued_balance** | **float** | Optional | The amount accrued and not yet payable. It resets on a payable date, unlike TotalAccrual, and the total consideration of each of the fund&#39;s transactions in the valuation point&#39;s window tagged with the fee&#39;s code in a Transaction/&lt;fund scope&gt;/FeeCode property comes off it. A negative balance, from deeming more than was due, nets off later accruals before anything is payable again, as a prepaid fee does. |
| **previous_accrued_balance** | **float** | Optional | The previous valuation point&#39;s AccruedBalance. |
| **calculation_details** | [FeeCalculationDetails](FeeCalculationDetails.md) | Optional | *No description available.* |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FeeAccrual import FeeAccrual

instance = FeeAccrual(
    effective_at=datetime.now(),  # required — The effective date for which the fee accrual has been calculated.
    code="...",  # required — The code of the fee for which the accrual has been calculated.
    name="...",  # required — The name of the fee for which the accrual has been calculated.
    calculation_base=0.0,  # optional — The basis the annual accrual derives from: the result of evaluating the fee&#39;s calculation base expression, or the configured annual amount for a fixed-amount fee.
    amount=0.0,  # optional — The result of applying the fee to the calculation base, and scaled down to a day.
    previous_accrual=0.0,  # optional — The previous valuation point&#39;s total accrual.
    previous_total_accrual=0.0,  # optional — The previous valuation point&#39;s total accrual.
    total_accrual=0.0,  # optional — The sum of the PreviousAccrual and Amount.
    cap_period_accrual=0.0,  # optional — The amount accrued so far in the current fee year (from the fee&#39;s AnchorDate), in the fund currency, against which an annual FeeCap is assessed.
    fee_cap_applied=True,  # optional — Whether the FeeCap reduced the amount accrued at this valuation point.
    fee_floor_applied=True,  # optional — Whether the FeeFloor raised the amount accrued at this valuation point.
    is_payable_date=True,  # optional — Whether the valuation point&#39;s window, from the day after the previous valuation point to this one, holds one of the fee&#39;s payable dates, set by its PayableFrequency and AnchorDate and rolled by its BusinessDayConvention.
    payable_date=datetime.now(),  # optional — The latest payable date of the fee in the valuation point&#39;s window, after business day adjustment. Null when the window holds no payable date.
    payable_amount=0.0,  # optional — The accrued balance that became payable at this valuation point: the previous valuation point&#39;s AccruedBalance plus the accrual through the end of the PayableDate, less what the fund&#39;s own transactions tagged with the fee&#39;s code in a Transaction/&lt;fund scope&gt;/FeeCode property deemed payable on or before it. Several payable dates in one window give one combined payable. Never negative: zero when the window holds no payable date, or when the balance due is not positive, as when tagged transactions already deemed more than was due. A share class&#39;s PayableAmount is its share of the fund&#39;s, apportioned by each class&#39;s balance due before deems, so the classes&#39; add up to the fund&#39;s.
    accrued_balance=0.0,  # optional — The amount accrued and not yet payable. It resets on a payable date, unlike TotalAccrual, and the total consideration of each of the fund&#39;s transactions in the valuation point&#39;s window tagged with the fee&#39;s code in a Transaction/&lt;fund scope&gt;/FeeCode property comes off it. A negative balance, from deeming more than was due, nets off later accruals before anything is payable again, as a prepaid fee does.
    previous_accrued_balance=0.0,  # optional — The previous valuation point&#39;s AccruedBalance.
    calculation_details=FeeCalculationDetails(...),  # optional
    links=[]  # optional
)
```

- [FeeCalculationDetails](FeeCalculationDetails.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


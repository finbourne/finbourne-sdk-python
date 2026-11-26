# FacilityRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **code** | **str** | Required | The code of the Facility, unique within the Fund. |
| **display_name** | **str** | Required | The name of the Facility. |
| **description** | **str** | Optional | A description for the Facility. |
| **lender** | **str** | Required | The name of the lender providing the Facility. |
| **limit** | **float** | Required | The committed limit of the Facility. Must be greater than zero. |
| **currency** | **str** | Required | The three-letter currency code in which the Facility is denominated. |
| **rate_reference** | **str** | Optional | The reference rate the Facility interest is based on, for example SOFR. Optional. |
| **margin** | **float** | Required | The margin over the reference rate, expressed as a decimal. Must be zero or greater. |
| **commitment_fee_rate** | **float** | Required | The annual commitment fee rate charged on the undrawn balance, expressed as a decimal. Must be zero or greater. |
| **day_count_convention** | **str** | Required | The day count convention used to accrue interest. One of: Act360, Act365, Act365F, Thirty360. |
| **available_from** | **datetime** | Required | The first date the Facility may be drawn, inclusive. A draw dated before it is refused. Required on creation; a Facility stored without one may be drawn on any date. |
| **maturity_date** | **datetime** | Optional | The last date the Facility may be drawn, inclusive. A draw dated after it is refused; a repayment is not. Optional; omit for a Facility with no maturity. |
| **limit_changes** | [List[FacilityLimitChange]](FacilityLimitChange.md) | Optional | Changes to the committed limit after the initial limit, each in force from its effective date until the next. Each must take effect after AvailableFrom and, when set, on or before MaturityDate. A draw is held to the limit in force on its date. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FacilityRequest import FacilityRequest

instance = FacilityRequest(
    code="...",  # required — The code of the Facility, unique within the Fund.
    display_name="...",  # required — The name of the Facility.
    description="...",  # optional — A description for the Facility.
    lender="...",  # required — The name of the lender providing the Facility.
    limit=0.0,  # required — The committed limit of the Facility. Must be greater than zero.
    currency="...",  # required — The three-letter currency code in which the Facility is denominated.
    rate_reference="...",  # optional — The reference rate the Facility interest is based on, for example SOFR. Optional.
    margin=0.0,  # required — The margin over the reference rate, expressed as a decimal. Must be zero or greater.
    commitment_fee_rate=0.0,  # required — The annual commitment fee rate charged on the undrawn balance, expressed as a decimal. Must be zero or greater.
    day_count_convention="...",  # required — The day count convention used to accrue interest. One of: Act360, Act365, Act365F, Thirty360.
    available_from=datetime.now(),  # required — The first date the Facility may be drawn, inclusive. A draw dated before it is refused. Required on creation; a Facility stored without one may be drawn on any date.
    maturity_date=datetime.now(),  # optional — The last date the Facility may be drawn, inclusive. A draw dated after it is refused; a repayment is not. Optional; omit for a Facility with no maturity.
    limit_changes=[]  # optional — Changes to the committed limit after the initial limit, each in force from its effective date until the next. Each must take effect after AvailableFrom and, when set, on or before MaturityDate. A draw is held to the limit in force on its date.
)
```

- [FacilityLimitChange](FacilityLimitChange.md) — used in `limit_changes`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


# AmortisationRecognitionSchedule

The points at which a portfolio recognises the amortisation its holdings accrue. Between two of them a holding  keeps the amortised cost of the last one, and what it has accrued since is reported as unrecognised. A disposal  recognises what the units disposed of had accrued. A schedule applies from the effective date it is set at, and  a later change leaves the recognition dates before it as they were.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **frequency** | **str** | Optional | Available values: Continuous, Daily, Weekly, Fortnightly, Monthly, Quarterly, SemiAnnual, Annual, DisposalOnly. |
| **reference_day** | **str** | Optional | Available values: Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday. |
| **year_end_month** | **int** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AmortisationRecognitionSchedule import AmortisationRecognitionSchedule

instance = AmortisationRecognitionSchedule(
    frequency="...",  # optional — Available values: Continuous, Daily, Weekly, Fortnightly, Monthly, Quarterly, SemiAnnual, Annual, DisposalOnly.
    reference_day="...",  # optional — Available values: Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday.
    year_end_month=0  # optional
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


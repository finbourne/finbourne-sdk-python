# ProcessingGroupExtraNavPoint

A one-off NAV point of a Processing Group, in addition to its schedule lines.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **local_date_time** | **str** | Required | The local date-time of the NAV point, as yyyy-MM-ddTHH:mm in the group&#39;s time zone on a group with  TimesOfDay, or the date (yyyy-MM-dd, run at UTC midnight) on a group without. |
| **nav_production_stage** | **str** | Optional | The NAV production stage the point produces: Estimate, Candidate or Final. Defaults to Estimate. Available values: Estimate, Candidate, Final. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ProcessingGroupExtraNavPoint import ProcessingGroupExtraNavPoint

instance = ProcessingGroupExtraNavPoint(
    local_date_time="...",  # required — The local date-time of the NAV point, as yyyy-MM-ddTHH:mm in the group&#39;s time zone on a group with  TimesOfDay, or the date (yyyy-MM-dd, run at UTC midnight) on a group without.
    nav_production_stage="..."  # optional — The NAV production stage the point produces: Estimate, Candidate or Final. Defaults to Estimate. Available values: Estimate, Candidate, Final.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


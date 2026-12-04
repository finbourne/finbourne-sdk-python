# ProcessingGroupNavPoint

One NAV point of a Processing Group with the members due at it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **nav_point** | **datetime** | Optional | The instant of the NAV point (UTC). |
| **local_date_time** | **str** | Optional | The local date-time of the NAV point in the Processing Group&#39;s time zone (yyyy-MM-ddTHH:mm), or the UTC date-time for a group without times of day. |
| **nav_production_stage** | **str** | Optional | The NAV production stage the NAV point produces: Estimate, Candidate or Final. |
| **valuation_date** | **str** | Optional | The valuation date of the NAV point: its local date in the Processing Group&#39;s time zone (yyyy-MM-dd). |
| **previous_business_date** | **str** | Optional | The business day before the valuation date (yyyy-MM-dd), by the holiday calendars of the schedule lines that give the NAV point (every line&#39;s for an extra NAV point or a member Add). Weekends are not business days. |
| **members** | [List[ProcessingGroupNavPointMember]](ProcessingGroupNavPointMember.md) | Optional | The members due at the NAV point: the fund list resolved at the point, less the list exception filter, less funds whose inception date is after the point, less member Removes, plus member Adds. Only funds the caller can read are returned. Can be empty. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ProcessingGroupNavPoint import ProcessingGroupNavPoint

instance = ProcessingGroupNavPoint(
    nav_point=datetime.now(),  # optional — The instant of the NAV point (UTC).
    local_date_time="...",  # optional — The local date-time of the NAV point in the Processing Group&#39;s time zone (yyyy-MM-ddTHH:mm), or the UTC date-time for a group without times of day.
    nav_production_stage="...",  # optional — The NAV production stage the NAV point produces: Estimate, Candidate or Final.
    valuation_date="...",  # optional — The valuation date of the NAV point: its local date in the Processing Group&#39;s time zone (yyyy-MM-dd).
    previous_business_date="...",  # optional — The business day before the valuation date (yyyy-MM-dd), by the holiday calendars of the schedule lines that give the NAV point (every line&#39;s for an extra NAV point or a member Add). Weekends are not business days.
    members=[]  # optional — The members due at the NAV point: the fund list resolved at the point, less the list exception filter, less funds whose inception date is after the point, less member Removes, plus member Adds. Only funds the caller can read are returned. Can be empty.
)
```

- [ProcessingGroupNavPointMember](ProcessingGroupNavPointMember.md) — used in `members`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


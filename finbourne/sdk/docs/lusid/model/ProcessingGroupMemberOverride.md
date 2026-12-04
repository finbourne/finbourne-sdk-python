# ProcessingGroupMemberOverride

A member override of a Processing Group: for one fund and NAV type, an extra NAV point (Add) or a NAV point the  member is left out of (Remove), at a local date and optional time in the group's time zone.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund_scope** | **str** | Required | The scope of the fund. |
| **fund_code** | **str** | Required | The code of the fund. |
| **nav_type_code** | **str** | Required | The code of the fund&#39;s NAV type, e.g. Official. Together with the fund it is the member. |
| **local_date** | **str** | Required | The local date (yyyy-MM-dd) in the group&#39;s time zone. |
| **local_time** | **str** | Optional | The local time (HH:mm) in the group&#39;s time zone. Required for an Add on a group with times of day. Without it a  Remove leaves the member out at every NAV point on the local date; a group without times of day takes no time. |
| **action** | **str** | Required | Add (the member gets an extra NAV point, at which only the members added there are due) or Remove (the member  is left out; the point must be scheduled). Available values: Add, Remove. |
| **nav_production_stage** | **str** | Optional | The NAV production stage an Add&#39;s NAV point produces: Estimate, Candidate or Final. Defaults to Estimate. Only an  Add takes one. Available values: Estimate, Candidate, Final. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ProcessingGroupMemberOverride import ProcessingGroupMemberOverride

instance = ProcessingGroupMemberOverride(
    fund_scope="...",  # required — The scope of the fund.
    fund_code="...",  # required — The code of the fund.
    nav_type_code="...",  # required — The code of the fund&#39;s NAV type, e.g. Official. Together with the fund it is the member.
    local_date="...",  # required — The local date (yyyy-MM-dd) in the group&#39;s time zone.
    local_time="...",  # optional — The local time (HH:mm) in the group&#39;s time zone. Required for an Add on a group with times of day. Without it a  Remove leaves the member out at every NAV point on the local date; a group without times of day takes no time.
    action="...",  # required — Add (the member gets an extra NAV point, at which only the members added there are due) or Remove (the member  is left out; the point must be scheduled). Available values: Add, Remove.
    nav_production_stage="..."  # optional — The NAV production stage an Add&#39;s NAV point produces: Estimate, Candidate or Final. Defaults to Estimate. Only an  Add takes one. Available values: Estimate, Candidate, Final.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


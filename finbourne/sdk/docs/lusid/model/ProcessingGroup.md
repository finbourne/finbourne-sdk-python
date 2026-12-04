# ProcessingGroup

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. |
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **display_name** | **str** | Optional | The name of the Processing Group. |
| **description** | **str** | Optional | A description for the Processing Group. |
| **schedule** | [ProcessingGroupSchedule](ProcessingGroupSchedule.md) | Optional | *No description available.* |
| **schedule_lines** | [List[ProcessingGroupSchedule]](ProcessingGroupSchedule.md) | Optional | The schedule lines of the Processing Group, each with its own effectiveFrom / effectiveAt, dates rule, times of day and NAV production stage. Their NAV points are unioned, and the same instant from two lines counts once, at the more advanced NAV production stage. Give either this or schedule, not both. |
| **time_zone** | **str** | Optional | The IANA time zone (tzdb id, e.g. Europe/London) the times of day of every schedule line are local to. Required when the schedule lines have times of day; without them each date runs at UTC midnight. Defaults to the time zone of schedule when that is given. |
| **date_exceptions** | **List[str]** | Optional | Local dates (yyyy-MM-dd) in the time zone on which the Processing Group does not run, and, on a group with times of day, local date-times (yyyy-MM-ddTHH:mm) of single NAV points it skips. A date-time must match a scheduled NAV point. Defaults to the date exceptions of schedule when that is given. |
| **extra_nav_points** | [List[ProcessingGroupExtraNavPoint]](ProcessingGroupExtraNavPoint.md) | Optional | One-off NAV points the Processing Group runs at in addition to its schedule lines, e.g. 24 December also at 16:00. Each must not already be scheduled. |
| **member_overrides** | [List[ProcessingGroupMemberOverride]](ProcessingGroupMemberOverride.md) | Optional | Member-level changes to the NAV points, each for one fund and NAV type at a local date and optional time in the time zone. An Add gives the member an extra NAV point, at which only the members added there are due, and still adds it where a date exception removes the point for everyone. A Remove leaves the member out at that point, or at every point on the local date when no time is given. The fund and NAV type must be a member of the group on the date, a Remove must remove a scheduled NAV point, and one member and point can have only one override. |
| **reference_list_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **workflow_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **resolved_reference_list** | [ReferenceList](ReferenceList.md) | Optional | *No description available.* |
| **run_as_user_id** | **str** | Optional | The id of the user every run the Processing Group starts executes as, typically a service user. Required while a workflow is linked, and cannot be removed while one is. |
| **list_exception_filter** | **str** | Optional | A filter selecting reference list items to exclude whenever this Processing Group resolves its reference list. Optional. |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ProcessingGroup import ProcessingGroup

instance = ProcessingGroup(
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime.
    id=ResourceId(...),  # required
    display_name="...",  # optional — The name of the Processing Group.
    description="...",  # optional — A description for the Processing Group.
    schedule=ProcessingGroupSchedule(...),  # optional
    schedule_lines=[],  # optional — The schedule lines of the Processing Group, each with its own effectiveFrom / effectiveAt, dates rule, times of day and NAV production stage. Their NAV points are unioned, and the same instant from two lines counts once, at the more advanced NAV production stage. Give either this or schedule, not both.
    time_zone="...",  # optional — The IANA time zone (tzdb id, e.g. Europe/London) the times of day of every schedule line are local to. Required when the schedule lines have times of day; without them each date runs at UTC midnight. Defaults to the time zone of schedule when that is given.
    date_exceptions=,  # optional — Local dates (yyyy-MM-dd) in the time zone on which the Processing Group does not run, and, on a group with times of day, local date-times (yyyy-MM-ddTHH:mm) of single NAV points it skips. A date-time must match a scheduled NAV point. Defaults to the date exceptions of schedule when that is given.
    extra_nav_points=[],  # optional — One-off NAV points the Processing Group runs at in addition to its schedule lines, e.g. 24 December also at 16:00. Each must not already be scheduled.
    member_overrides=[],  # optional — Member-level changes to the NAV points, each for one fund and NAV type at a local date and optional time in the time zone. An Add gives the member an extra NAV point, at which only the members added there are due, and still adds it where a date exception removes the point for everyone. A Remove leaves the member out at that point, or at every point on the local date when no time is given. The fund and NAV type must be a member of the group on the date, a Remove must remove a scheduled NAV point, and one member and point can have only one override.
    reference_list_id=ResourceId(...),  # optional
    workflow_id=ResourceId(...),  # optional
    resolved_reference_list=ReferenceList(...),  # optional
    run_as_user_id="...",  # optional — The id of the user every run the Processing Group starts executes as, typically a service user. Required while a workflow is linked, and cannot be removed while one is.
    list_exception_filter="...",  # optional — A filter selecting reference list items to exclude whenever this Processing Group resolves its reference list. Optional.
    version=Version(...),  # optional
    links=[]  # optional
)
```

- [ResourceId](ResourceId.md)
- [ProcessingGroupSchedule](ProcessingGroupSchedule.md)
- [ProcessingGroupSchedule](ProcessingGroupSchedule.md) — used in `schedule_lines`
- [ProcessingGroupExtraNavPoint](ProcessingGroupExtraNavPoint.md) — used in `extra_nav_points`
- [ProcessingGroupMemberOverride](ProcessingGroupMemberOverride.md) — used in `member_overrides`
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ReferenceList](ReferenceList.md)
- [Version](Version.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


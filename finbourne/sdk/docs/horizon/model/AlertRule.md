# AlertRule

An alert rule on an integration instance. Finbourne.Horizon.Integrations.Web.Dto.AlertRule.Type selects the rule and decides which of the optional fields apply. A field that does not belong to the selected type is rejected.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **type** | **str** | Required | The rule type (Allowed: MustStartBy, CompleteBy, MaxDuration, FailedAfterRetries, ConsecutiveFailures, MinimumRecords, FailedOrSkipped, Stale, DisabledOrUnscheduled, SchemaChanged) |
| **severity** | **str** | Optional | The severity alerts from this rule are raised at (Allowed: Critical, High, Medium, Low, Informational). Critical pages on-call for a client-facing outage. High needs action today. Medium is a missed or late run. Low is an overrun or record-count check. Informational never pages. Defaults per type when omitted are Medium for MustStartBy, CompleteBy, FailedAfterRetries and Stale, High for ConsecutiveFailures and DisabledOrUnscheduled and SchemaChanged, and Low for MaxDuration, MinimumRecords and FailedOrSkipped. |
| **time_of_day** | **str** | Optional | MustStartBy and CompleteBy. The local time of day, as HH:mm, that is the deadline. Either this or AfterScheduleMinutes. |
| **time_zone** | **str** | Optional | MustStartBy and CompleteBy. The IANA or Windows time zone id that TimeOfDay is expressed in. The schedule&#39;s zone when omitted. |
| **days_of_week** | **List[str]** | Optional | MustStartBy and CompleteBy. The days the rule applies on, by name (e.g. Monday). Every day when omitted. |
| **grace_minutes** | **int** | Optional | MustStartBy, CompleteBy and DisabledOrUnscheduled. Minutes past the deadline, or since the instance was disabled, before the condition counts as a breach. 0 when omitted. |
| **after_schedule_minutes** | **int** | Optional | MustStartBy and CompleteBy. The deadline is this many minutes after each cron occurrence of the instance&#39;s time trigger. Either this or TimeOfDay. |
| **approaching_at** | **float** | Optional | MustStartBy and CompleteBy. Raise an Informational early warning when this fraction (0 to 1 exclusive) of the time from the schedule occurrence to the deadline has passed with no run. No early warning when omitted. |
| **max_minutes** | **int** | Optional | MaxDuration. Alert once a run has been running for longer than this many minutes. Minimum 10. Either this or BaselineMultiplier. |
| **include_paused** | **bool** | Optional | MaxDuration. Also measure paused runs. False when omitted. |
| **baseline_multiplier** | **float** | Optional | MaxDuration. Alert once a run exceeds this multiple of the median duration of recent successful runs, never less than 5 minutes. Either this or MaxMinutes. |
| **baseline_runs** | **int** | Optional | MaxDuration and MinimumRecords. How many recent completed runs the baseline median is taken over. 14 when neither this nor BaselineDays is set. Either this or BaselineDays. A baseline never spans more than 60 runs. |
| **alert_on_first_failure** | **bool** | Optional | FailedAfterRetries only. Also alert on the first failure of a retry chain, not only when the retries are exhausted. False when omitted. |
| **count** | **int** | Optional | ConsecutiveFailures only. How many consecutive failed runs, with no success between, raise the alert. 3 when omitted. |
| **baseline_floor** | **float** | Optional | MinimumRecords. Alert when a completed run processed fewer records than this fraction (0 to 1) of the baseline median. |
| **max_failed_count** | **int** | Optional | FailedOrSkipped. Alert when more than this many records of an ended run failed. |
| **max_failed_percent** | **float** | Optional | FailedOrSkipped. Alert when more than this percentage (0 to 100) of an ended run&#39;s records failed. |
| **max_skipped_count** | **int** | Optional | FailedOrSkipped. Alert when more than this many records of an ended run were skipped. |
| **max_skipped_percent** | **float** | Optional | FailedOrSkipped. Alert when more than this percentage (0 to 100) of an ended run&#39;s records were skipped. |
| **count_unfinished_as_failed** | **bool** | Optional | FailedOrSkipped. Count records that reached neither Loaded nor Failed as failed. False when omitted. |
| **stale_after_minutes** | **int** | Optional | Stale only. Alert when no run has started for this many minutes. Measured from the instance&#39;s creation until its first run. |
| **active_window** | **str** | Optional | Stale only. The local window, as HH:mm-HH:mm in the trigger&#39;s time zone, inside which silence counts. A window ending before it starts spans midnight. Around the clock when omitted. |
| **baseline_days** | **int** | Optional | MaxDuration and MinimumRecords. Take the baseline over the completed runs of the last this many days instead of a fixed number of runs, the most recent 60 of them at most. Either this or BaselineRuns. |
| **baseline_mode** | **str** | Optional | MinimumRecords only. Which earlier runs the baseline is taken over (Allowed: AllRuns, SameWeekday, MonthEndOnly). AllRuns when omitted. MonthEndOnly compares only runs completed on the last weekday of a month (trigger time zone, holidays not considered) with each other. Minimum applies to every run. |
| **minimum_floor** | **int** | Optional | MaxDuration only. The baseline limit is never below this many minutes. 5 when omitted. |
| **schedule_scope** | **str** | Optional | MustStartBy, CompleteBy and FailedAfterRetries. With ScheduleCode, applies the rule to a LUSID Scheduler schedule instead of this instance&#39;s runs. The schedule&#39;s own cron and time zone drive the deadline. |
| **schedule_code** | **str** | Optional | MustStartBy, CompleteBy and FailedAfterRetries. The code of the LUSID Scheduler schedule, with ScheduleScope. |
| **ignore_added** | **bool** | Optional | SchemaChanged only. Do not alert when columns were only added. False when omitted. |
| **watched_fields** | **List[str]** | Optional | SchemaChanged only. Alert only when one of these columns is added or removed. Every column when omitted. |
| **state** | **str** | Optional | Read only. The rule&#39;s current state on this instance: OK, Approaching or Breached. Ignored on create and update. *(read-only)* |
| **last_evaluated_at** | **datetime** | Optional | Read only. When the monitoring service last evaluated the rules. Ignored on create and update. *(read-only)* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.AlertRule import AlertRule

instance = AlertRule(
    type="...",  # required — The rule type (Allowed: MustStartBy, CompleteBy, MaxDuration, FailedAfterRetries, ConsecutiveFailures, MinimumRecords, FailedOrSkipped, Stale, DisabledOrUnscheduled, SchemaChanged)
    severity="...",  # optional — The severity alerts from this rule are raised at (Allowed: Critical, High, Medium, Low, Informational). Critical pages on-call for a client-facing outage. High needs action today. Medium is a missed or late run. Low is an overrun or record-count check. Informational never pages. Defaults per type when omitted are Medium for MustStartBy, CompleteBy, FailedAfterRetries and Stale, High for ConsecutiveFailures and DisabledOrUnscheduled and SchemaChanged, and Low for MaxDuration, MinimumRecords and FailedOrSkipped.
    time_of_day="...",  # optional — MustStartBy and CompleteBy. The local time of day, as HH:mm, that is the deadline. Either this or AfterScheduleMinutes.
    time_zone="...",  # optional — MustStartBy and CompleteBy. The IANA or Windows time zone id that TimeOfDay is expressed in. The schedule&#39;s zone when omitted.
    days_of_week=,  # optional — MustStartBy and CompleteBy. The days the rule applies on, by name (e.g. Monday). Every day when omitted.
    grace_minutes=0,  # optional — MustStartBy, CompleteBy and DisabledOrUnscheduled. Minutes past the deadline, or since the instance was disabled, before the condition counts as a breach. 0 when omitted.
    after_schedule_minutes=0,  # optional — MustStartBy and CompleteBy. The deadline is this many minutes after each cron occurrence of the instance&#39;s time trigger. Either this or TimeOfDay.
    approaching_at=0.0,  # optional — MustStartBy and CompleteBy. Raise an Informational early warning when this fraction (0 to 1 exclusive) of the time from the schedule occurrence to the deadline has passed with no run. No early warning when omitted.
    max_minutes=0,  # optional — MaxDuration. Alert once a run has been running for longer than this many minutes. Minimum 10. Either this or BaselineMultiplier.
    include_paused=True,  # optional — MaxDuration. Also measure paused runs. False when omitted.
    baseline_multiplier=0.0,  # optional — MaxDuration. Alert once a run exceeds this multiple of the median duration of recent successful runs, never less than 5 minutes. Either this or MaxMinutes.
    baseline_runs=0,  # optional — MaxDuration and MinimumRecords. How many recent completed runs the baseline median is taken over. 14 when neither this nor BaselineDays is set. Either this or BaselineDays. A baseline never spans more than 60 runs.
    alert_on_first_failure=True,  # optional — FailedAfterRetries only. Also alert on the first failure of a retry chain, not only when the retries are exhausted. False when omitted.
    count=0,  # optional — ConsecutiveFailures only. How many consecutive failed runs, with no success between, raise the alert. 3 when omitted.
    baseline_floor=0.0,  # optional — MinimumRecords. Alert when a completed run processed fewer records than this fraction (0 to 1) of the baseline median.
    max_failed_count=0,  # optional — FailedOrSkipped. Alert when more than this many records of an ended run failed.
    max_failed_percent=0.0,  # optional — FailedOrSkipped. Alert when more than this percentage (0 to 100) of an ended run&#39;s records failed.
    max_skipped_count=0,  # optional — FailedOrSkipped. Alert when more than this many records of an ended run were skipped.
    max_skipped_percent=0.0,  # optional — FailedOrSkipped. Alert when more than this percentage (0 to 100) of an ended run&#39;s records were skipped.
    count_unfinished_as_failed=True,  # optional — FailedOrSkipped. Count records that reached neither Loaded nor Failed as failed. False when omitted.
    stale_after_minutes=0,  # optional — Stale only. Alert when no run has started for this many minutes. Measured from the instance&#39;s creation until its first run.
    active_window="...",  # optional — Stale only. The local window, as HH:mm-HH:mm in the trigger&#39;s time zone, inside which silence counts. A window ending before it starts spans midnight. Around the clock when omitted.
    baseline_days=0,  # optional — MaxDuration and MinimumRecords. Take the baseline over the completed runs of the last this many days instead of a fixed number of runs, the most recent 60 of them at most. Either this or BaselineRuns.
    baseline_mode="...",  # optional — MinimumRecords only. Which earlier runs the baseline is taken over (Allowed: AllRuns, SameWeekday, MonthEndOnly). AllRuns when omitted. MonthEndOnly compares only runs completed on the last weekday of a month (trigger time zone, holidays not considered) with each other. Minimum applies to every run.
    minimum_floor=0,  # optional — MaxDuration only. The baseline limit is never below this many minutes. 5 when omitted.
    schedule_scope="...",  # optional — MustStartBy, CompleteBy and FailedAfterRetries. With ScheduleCode, applies the rule to a LUSID Scheduler schedule instead of this instance&#39;s runs. The schedule&#39;s own cron and time zone drive the deadline.
    schedule_code="...",  # optional — MustStartBy, CompleteBy and FailedAfterRetries. The code of the LUSID Scheduler schedule, with ScheduleScope.
    ignore_added=True,  # optional — SchemaChanged only. Do not alert when columns were only added. False when omitted.
    watched_fields=,  # optional — SchemaChanged only. Alert only when one of these columns is added or removed. Every column when omitted.
    state="...",  # optional — Read only. The rule&#39;s current state on this instance: OK, Approaching or Breached. Ignored on create and update.
    last_evaluated_at=datetime.now()  # optional — Read only. When the monitoring service last evaluated the rules. Ignored on create and update.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


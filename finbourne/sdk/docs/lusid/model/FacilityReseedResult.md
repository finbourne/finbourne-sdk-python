# FacilityReseedResult

The outcome of re-seeding a Facility's balance from the draws and repayments booked on it, or of a dry run of it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **facility_code** | **str** | Required | The code of the Facility re-seeded. |
| **currency** | **str** | Required | The currency of the Facility, which every amount in the result is in. |
| **dry_run** | **bool** | Required | Whether this was a dry run, which writes nothing. |
| **status** | **str** | Required | The outcome. Available values: Reseeded (the balance was written from the booked draws and repayments), Unchanged (the balance already matched them, so nothing was written), WouldReseed (a dry run that would write the balance), Unattributable (a dry run that found draws or repayments naming the Facility on allocation maps whose structureMemberId is not their member fund; a re-seed is refused with 409 FacilityFlowsUnattributable until the maps are fixed). |
| **drawn_before** | **float** | Optional | What the stored balance had outstanding before the re-seed. Absent when the Facility had no balance. |
| **seed_version_before** | **int** | Optional | The seed rule the stored balance was seeded by before the re-seed; 0 for a balance stored before re-seeding existed, which the first draw or repayment on the Facility re-seeds. Absent when the Facility had no balance. |
| **drawn** | **float** | Required | What the booked draws and repayments have outstanding, including events still in Booking status: the balance the Facility&#39;s limit is judged on. |
| **movement_count** | **int** | Required | How many draws and repayments are booked on the Facility. |
| **booking_in_progress** | [List[FacilityReseedFlow]](FacilityReseedFlow.md) | Required | The draws and repayments of events still in Booking status. They count in the balance and the headroom, are left out of both sides of the payable check as in flight, and are reported with a FacilityBookingInProgress warning. |
| **unattributable_flows** | [List[FacilityReseedFlow]](FacilityReseedFlow.md) | Required | The draws and repayments naming the Facility on allocation maps whose structureMemberId is not their member fund: not a fund, or not the fund the map&#39;s fund structure places it on. Only listed by a dry run; empty otherwise. |
| **as_at** | **datetime** | Required | The asAt the balance was written at, or the asAt a dry run or an unchanged re-seed read at. |
| **warnings** | [List[Warning]](Warning.md) | Optional | Warnings about the re-seed: FacilityBookingInProgress, or FacilityPayableBreak when the payable check finds breaks. |
| **payable_check** | [FacilityPayableCheck](FacilityPayableCheck.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FacilityReseedResult import FacilityReseedResult

instance = FacilityReseedResult(
    facility_code="...",  # required — The code of the Facility re-seeded.
    currency="...",  # required — The currency of the Facility, which every amount in the result is in.
    dry_run=True,  # required — Whether this was a dry run, which writes nothing.
    status="...",  # required — The outcome. Available values: Reseeded (the balance was written from the booked draws and repayments), Unchanged (the balance already matched them, so nothing was written), WouldReseed (a dry run that would write the balance), Unattributable (a dry run that found draws or repayments naming the Facility on allocation maps whose structureMemberId is not their member fund; a re-seed is refused with 409 FacilityFlowsUnattributable until the maps are fixed).
    drawn_before=0.0,  # optional — What the stored balance had outstanding before the re-seed. Absent when the Facility had no balance.
    seed_version_before=0,  # optional — The seed rule the stored balance was seeded by before the re-seed; 0 for a balance stored before re-seeding existed, which the first draw or repayment on the Facility re-seeds. Absent when the Facility had no balance.
    drawn=0.0,  # required — What the booked draws and repayments have outstanding, including events still in Booking status: the balance the Facility&#39;s limit is judged on.
    movement_count=0,  # required — How many draws and repayments are booked on the Facility.
    booking_in_progress=[],  # required — The draws and repayments of events still in Booking status. They count in the balance and the headroom, are left out of both sides of the payable check as in flight, and are reported with a FacilityBookingInProgress warning.
    unattributable_flows=[],  # required — The draws and repayments naming the Facility on allocation maps whose structureMemberId is not their member fund: not a fund, or not the fund the map&#39;s fund structure places it on. Only listed by a dry run; empty otherwise.
    as_at=datetime.now(),  # required — The asAt the balance was written at, or the asAt a dry run or an unchanged re-seed read at.
    warnings=[],  # optional — Warnings about the re-seed: FacilityBookingInProgress, or FacilityPayableBreak when the payable check finds breaks.
    payable_check=FacilityPayableCheck(...)  # required
)
```

- [FacilityReseedFlow](FacilityReseedFlow.md) — used in `booking_in_progress`
- [FacilityReseedFlow](FacilityReseedFlow.md) — used in `unattributable_flows`
- [Warning](Warning.md) — used in `warnings`
- [FacilityPayableCheck](FacilityPayableCheck.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


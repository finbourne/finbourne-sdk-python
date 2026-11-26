# FacilityPayableCheck

A Facility's principal balance checked against the facility payable in the Fund's journal, at every date.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **status** | **str** | Required | The outcome. Available values: Agrees (the principal balance equals the payable at every date), Differs (they differ on at least one date, listed in differences, or payable lines name the Facility in another currency, listed in otherCurrencyLines), NotAvailable (the Fund&#39;s journal could not be read; see reason). |
| **payable_accounts** | **List[str]** | Required | The general ledger accounts the Fund&#39;s posting rules mapped the Facility&#39;s principal lines to. |
| **balance** | **float** | Required | The Facility&#39;s principal balance after its last movement, events in Booking status left out. |
| **payable** | **float** | Required | The principal on the facility payable naming the Facility after its last line, the lines of events in Booking status left out. |
| **differences** | [List[FacilityPayableDifference]](FacilityPayableDifference.md) | Required | Every date on which the principal balance and the payable differ, each as it stands at the end of that date. |
| **in_flight_lines** | [List[FacilityPayableLine]](FacilityPayableLine.md) | Required | The payable lines of events still in Booking status, left out of the comparison as their movements are. |
| **unexplained_lines** | [List[FacilityPayableLine]](FacilityPayableLine.md) | Required | Principal lines naming the Facility that no facility event or allocation event booked, such as hand-keyed principal. They are in the comparison, so they show as differences. |
| **unattributed_lines** | [List[FacilityPayableLine]](FacilityPayableLine.md) | Required | Principal lines of the Fund that name no Facility, so no Facility&#39;s balance carries them. Listed as breaks; they are not compared. |
| **reason** | **str** | Optional | Why the check could not be made, when the status is NotAvailable; or, otherwise, that the Fund&#39;s journal could not be read to the asAt and was read only to the Facility&#39;s last movement, so a payable line after it is not seen. |
| **other_currency_lines** | [List[FacilityPayableLine]](FacilityPayableLine.md) | Required | Principal lines naming the Facility in a currency other than the Facility&#39;s. A Facility is drawn and repaid in its own currency, so they are not converted or compared, and make the status Differs. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FacilityPayableCheck import FacilityPayableCheck

instance = FacilityPayableCheck(
    status="...",  # required — The outcome. Available values: Agrees (the principal balance equals the payable at every date), Differs (they differ on at least one date, listed in differences, or payable lines name the Facility in another currency, listed in otherCurrencyLines), NotAvailable (the Fund&#39;s journal could not be read; see reason).
    payable_accounts=,  # required — The general ledger accounts the Fund&#39;s posting rules mapped the Facility&#39;s principal lines to.
    balance=0.0,  # required — The Facility&#39;s principal balance after its last movement, events in Booking status left out.
    payable=0.0,  # required — The principal on the facility payable naming the Facility after its last line, the lines of events in Booking status left out.
    differences=[],  # required — Every date on which the principal balance and the payable differ, each as it stands at the end of that date.
    in_flight_lines=[],  # required — The payable lines of events still in Booking status, left out of the comparison as their movements are.
    unexplained_lines=[],  # required — Principal lines naming the Facility that no facility event or allocation event booked, such as hand-keyed principal. They are in the comparison, so they show as differences.
    unattributed_lines=[],  # required — Principal lines of the Fund that name no Facility, so no Facility&#39;s balance carries them. Listed as breaks; they are not compared.
    reason="...",  # optional — Why the check could not be made, when the status is NotAvailable; or, otherwise, that the Fund&#39;s journal could not be read to the asAt and was read only to the Facility&#39;s last movement, so a payable line after it is not seen.
    other_currency_lines=[]  # required — Principal lines naming the Facility in a currency other than the Facility&#39;s. A Facility is drawn and repaid in its own currency, so they are not converted or compared, and make the status Differs.
)
```

- [FacilityPayableDifference](FacilityPayableDifference.md) — used in `differences`
- [FacilityPayableLine](FacilityPayableLine.md) — used in `in_flight_lines`
- [FacilityPayableLine](FacilityPayableLine.md) — used in `unexplained_lines`
- [FacilityPayableLine](FacilityPayableLine.md) — used in `unattributed_lines`
- [FacilityPayableLine](FacilityPayableLine.md) — used in `other_currency_lines`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


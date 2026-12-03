# TpfTransactionSearchResponse

TPF send history record
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **transaction_id** | **str** | Required | Transaction identifier |
| **instance_id** | **UUID** | Required | Integration instance ID where the transaction was processed |
| **instance_name** | **str** | Required | Integration instance name |
| **batch_id** | **UUID** | Required | Unique identifier of the batch |
| **run_id** | **UUID** | Required | The run that processed the transaction for this instance, as shown in run monitoring |
| **run_start_time** | **datetime** | Required | Timestamp when the batch/run started |
| **publication_status** | **str** | Required | Outcome of the transaction&#39;s build (Sent | Skipped | Failed) |
| **outcome** | **str** | Required | The same value as PublicationStatus under the name the screens use; PublicationStatus stays for existing clients. |
| **event_type** | **str** | Optional | The TPF event type that triggered this publication (New, Amended, Cancelled, NothingToDo, InstrumentMatured, InstrumentPartialClosure, InstrumentFullClosure, InstrumentInterestPayment, LastSentPropertyUpdated). Null for rows persisted before it was recorded, for transactions skipped as excluded, and for rows written before the build computed it (for example a transaction not found in LUSID). Never Queued: the search returns built rows only. Distinct from PublicationStatus, which says what happened to the row. |
| **instrument_name** | **str** | Required | Instrument name |
| **instrument_type** | **str** | Required | Instrument type |
| **trade_date** | **datetime** | Optional | Trade date and time of the transaction, which From and To match on; for an instrument event, that of the transaction it belongs to. A generated term deposit leg (interest or principal) is a transaction of its own and carries the leg&#39;s own date, which for the principal leg is the maturity day. Null when the run read no transaction. Rows recorded before this release hold, as midnight UTC, the day the run then stored, which was mostly when LUSID recorded the transaction or, for a maturity, its maturity date |
| **settlement_date** | **datetime** | Optional | Settlement date and time of the transaction; null when it has none or the run read no transaction. Rows recorded before this release hold midnight UTC of the day stored |
| **skip_reason** | **str** | Optional | Reason the transaction was skipped (if applicable) |
| **file_name** | **str** | Optional | Output file associated with the publication run |
| **destinations** | **List[str]** | Optional | Destinations to which the transaction was published |
| **portfolio_code** | **str** | Optional | PortfolioCode showing portfolio code |
| **portfolio_scope** | **str** | Optional | PortfolioScope displaying portfolio scope |
| **failure_reason** | **str** | Optional | FailureReason to show failure reason |
| **failure_stage** | **str** | Optional | Stage at which a failed transaction failed: Build or Delivery |
| **sent_at** | **datetime** | Optional | When the transaction was sent, which is when its file reached a destination. Empty for Skipped and Failed rows |
| **instrument_id** | **str** | Optional | InstrumentId showing instrument id of transaction |
| **instrument_scope** | **str** | Optional | The scope the build resolved the instrument in; null for rows built before it was recorded |
| **latest_entry_time** | **datetime** | Optional | When LUSID recorded the version of the transaction the run read (its cancel time once cancelled), rounded up to the microsecond to use as an As At; a generated leg carries its own, or its placement&#39;s cancel time. Not to be compared for equality with LUSID&#39;s entryDateTime. Null when the run read no transaction, and for older rows |
| **is_latest_for_replay** | **bool** | Required | True for the one row the replay endpoint judges this transaction on: the newest row for the transaction ID in the row&#39;s own portfolio scope and code on this instance, passing over a Skipped row written because a replay could not replay the transaction. The row&#39;s own portfolio is the one recorded on the row, not the portfolio shown from the batched transaction, so a row with no portfolio of its own is never marked. It is worked out over all of the instance&#39;s rows, whatever the date range, status, filter, sort or page, so at most one row per transaction, portfolio and instance is marked, and none when every row is such a Skipped row. Not filterable or sortable. Unrelated to latestEntryTime |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.TpfTransactionSearchResponse import TpfTransactionSearchResponse

instance = TpfTransactionSearchResponse(
    transaction_id="...",  # required — Transaction identifier
    instance_id="...",  # required — Integration instance ID where the transaction was processed
    instance_name="...",  # required — Integration instance name
    batch_id="...",  # required — Unique identifier of the batch
    run_id="...",  # required — The run that processed the transaction for this instance, as shown in run monitoring
    run_start_time=datetime.now(),  # required — Timestamp when the batch/run started
    publication_status="...",  # required — Outcome of the transaction&#39;s build (Sent | Skipped | Failed)
    outcome="...",  # required — The same value as PublicationStatus under the name the screens use; PublicationStatus stays for existing clients.
    event_type="...",  # optional — The TPF event type that triggered this publication (New, Amended, Cancelled, NothingToDo, InstrumentMatured, InstrumentPartialClosure, InstrumentFullClosure, InstrumentInterestPayment, LastSentPropertyUpdated). Null for rows persisted before it was recorded, for transactions skipped as excluded, and for rows written before the build computed it (for example a transaction not found in LUSID). Never Queued: the search returns built rows only. Distinct from PublicationStatus, which says what happened to the row.
    instrument_name="...",  # required — Instrument name
    instrument_type="...",  # required — Instrument type
    trade_date=datetime.now(),  # optional — Trade date and time of the transaction, which From and To match on; for an instrument event, that of the transaction it belongs to. A generated term deposit leg (interest or principal) is a transaction of its own and carries the leg&#39;s own date, which for the principal leg is the maturity day. Null when the run read no transaction. Rows recorded before this release hold, as midnight UTC, the day the run then stored, which was mostly when LUSID recorded the transaction or, for a maturity, its maturity date
    settlement_date=datetime.now(),  # optional — Settlement date and time of the transaction; null when it has none or the run read no transaction. Rows recorded before this release hold midnight UTC of the day stored
    skip_reason="...",  # optional — Reason the transaction was skipped (if applicable)
    file_name="...",  # optional — Output file associated with the publication run
    destinations=,  # optional — Destinations to which the transaction was published
    portfolio_code="...",  # optional — PortfolioCode showing portfolio code
    portfolio_scope="...",  # optional — PortfolioScope displaying portfolio scope
    failure_reason="...",  # optional — FailureReason to show failure reason
    failure_stage="...",  # optional — Stage at which a failed transaction failed: Build or Delivery
    sent_at=datetime.now(),  # optional — When the transaction was sent, which is when its file reached a destination. Empty for Skipped and Failed rows
    instrument_id="...",  # optional — InstrumentId showing instrument id of transaction
    instrument_scope="...",  # optional — The scope the build resolved the instrument in; null for rows built before it was recorded
    latest_entry_time=datetime.now(),  # optional — When LUSID recorded the version of the transaction the run read (its cancel time once cancelled), rounded up to the microsecond to use as an As At; a generated leg carries its own, or its placement&#39;s cancel time. Not to be compared for equality with LUSID&#39;s entryDateTime. Null when the run read no transaction, and for older rows
    is_latest_for_replay=True  # required — True for the one row the replay endpoint judges this transaction on: the newest row for the transaction ID in the row&#39;s own portfolio scope and code on this instance, passing over a Skipped row written because a replay could not replay the transaction. The row&#39;s own portfolio is the one recorded on the row, not the portfolio shown from the batched transaction, so a row with no portfolio of its own is never marked. It is worked out over all of the instance&#39;s rows, whatever the date range, status, filter, sort or page, so at most one row per transaction, portfolio and instance is marked, and none when every row is such a Skipped row. Not filterable or sortable. Unrelated to latestEntryTime
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


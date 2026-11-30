# TransactionResponse

Response containing details of a single transaction for a run. A transaction built twice in one batch appears once per build. FailureStage says whether a failed transaction failed while being built (Build) or while its file was being delivered (Delivery).
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **transaction_id** | **str** | Required | *No description available.* |
| **publication_status** | **str** | Required | The outcome the screens show for this row: Sent, Skipped or Failed, or the element status for an element not yet built. |
| **portfolio_scope** | **str** | Optional | *No description available.* |
| **portfolio_code** | **str** | Optional | *No description available.* |
| **instrument_id** | **str** | Optional | *No description available.* |
| **instrument_type** | **str** | Optional | *No description available.* |
| **instrument_name** | **str** | Optional | *No description available.* |
| **trade_date** | **datetime** | Optional | Trade date and time of the transaction, in UTC; for an instrument event, that of the transaction it belongs to. A generated term deposit leg (interest or principal) is a transaction of its own and carries the leg&#39;s own date, which for the principal leg is the maturity day. Null when the run read no transaction or the element was not built. Rows recorded before this release hold midnight UTC of the day the run then stored. |
| **settlement_date** | **datetime** | Optional | Settlement date and time of the transaction, in UTC; null when it has none, the run read no transaction or the element was not built. Rows recorded before this release hold midnight UTC of the day stored. |
| **status** | **str** | Required | The batch element&#39;s processing state as the worker left it, not the outcome; read PublicationStatus for that. |
| **skip_reason** | **str** | Optional | *No description available.* |
| **failure_reason** | **str** | Optional | *No description available.* |
| **output_file_name** | **str** | Optional | *No description available.* |
| **sent_at** | **datetime** | Optional | *No description available.* |
| **destinations** | [List[DestinationResponse]](DestinationResponse.md) | Required | *No description available.* |
| **failure_stage** | **str** | Optional | *No description available.* |
| **instrument_scope** | **str** | Optional | The scope the build resolved the instrument in; null for rows built before it was recorded. |
| **outcome** | **str** | Required | The same value as PublicationStatus under the name the screens use; PublicationStatus stays for existing clients. |
| **event_type** | **str** | Optional | The TPF event type that triggered this publication (New, Amended, Cancelled, ...); Queued for an element not yet built; null otherwise. |
| **latest_entry_time** | **datetime** | Optional | When LUSID recorded the version of the transaction the run read (its cancel time once cancelled), rounded up to the microsecond to use as an As At; a generated leg carries its own, or its placement&#39;s cancel time. Not to be compared for equality with LUSID&#39;s entryDateTime. Null when the run read no transaction, for an element not built yet, and for older rows. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.horizon.models.TransactionResponse import TransactionResponse

instance = TransactionResponse(
    transaction_id="...",  # required
    publication_status="...",  # required — The outcome the screens show for this row: Sent, Skipped or Failed, or the element status for an element not yet built.
    portfolio_scope="...",  # optional
    portfolio_code="...",  # optional
    instrument_id="...",  # optional
    instrument_type="...",  # optional
    instrument_name="...",  # optional
    trade_date=datetime.now(),  # optional — Trade date and time of the transaction, in UTC; for an instrument event, that of the transaction it belongs to. A generated term deposit leg (interest or principal) is a transaction of its own and carries the leg&#39;s own date, which for the principal leg is the maturity day. Null when the run read no transaction or the element was not built. Rows recorded before this release hold midnight UTC of the day the run then stored.
    settlement_date=datetime.now(),  # optional — Settlement date and time of the transaction, in UTC; null when it has none, the run read no transaction or the element was not built. Rows recorded before this release hold midnight UTC of the day stored.
    status="...",  # required — The batch element&#39;s processing state as the worker left it, not the outcome; read PublicationStatus for that.
    skip_reason="...",  # optional
    failure_reason="...",  # optional
    output_file_name="...",  # optional
    sent_at=datetime.now(),  # optional
    destinations=[],  # required
    failure_stage="...",  # optional
    instrument_scope="...",  # optional — The scope the build resolved the instrument in; null for rows built before it was recorded.
    outcome="...",  # required — The same value as PublicationStatus under the name the screens use; PublicationStatus stays for existing clients.
    event_type="...",  # optional — The TPF event type that triggered this publication (New, Amended, Cancelled, ...); Queued for an element not yet built; null otherwise.
    latest_entry_time=datetime.now()  # optional — When LUSID recorded the version of the transaction the run read (its cancel time once cancelled), rounded up to the microsecond to use as an As At; a generated leg carries its own, or its placement&#39;s cancel time. Not to be compared for equality with LUSID&#39;s entryDateTime. Null when the run read no transaction, for an element not built yet, and for older rows.
)
```

- [DestinationResponse](DestinationResponse.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


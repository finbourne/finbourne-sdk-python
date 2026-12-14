# FinalisedValuationPoint

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **code** | **str** | Required | The unique code of the Valuation Point. The Valuation Point Code, together with the Fund Scope and Code, uniquely identifies a Valuation Point. |
| **finalised_from_variant** | **str** | Optional | The variant of the Estimate Valuation Point that was finalised to create the Finalised Valuation Point. |
| **display_name** | **str** | Required | The name of the Fund Calendar entry. |
| **description** | **str** | Optional | A description for the Fund Calendar entry. |
| **nav_type_code** | **str** | Required | The navTypeCode of the Fund Calendar Entry. This is the code of the NAV type that this Calendar Entry is associated with. |
| **timeline_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **previous_entry** | [PreviousFundCalendarEntry](PreviousFundCalendarEntry.md) | Optional | *No description available.* |
| **effective_at** | **datetime** | Optional | The effective at of the Calendar Entry. |
| **as_at** | **datetime** | Required | The asAt datetime for the Calendar Entry. |
| **entry_type** | **str** | Required | The type of the Fund Calendar Entry. Available values: FinalisedValuationPoint, FundEstimateValuationPoint, FundBookmark. |
| **status** | **str** | Optional | The status of the Fund Calendar Entry. Can be &#39;Estimate&#39;, &#39;Unofficial&#39;, &#39;Final&#39; or, on a back-filled follower Nav Type&#39;s reporting-from point, &#39;Initialising&#39;. |
| **apply_clear_down** | **bool** | Required | Set to true if that closed period should have the clear down applied. |
| **holdings_as_at_override** | **datetime** | Optional | The optional AsAt Override to use for building holdings in the Valuation Point. Defaults to QueryAsAt. |
| **valuations_as_at_override** | **datetime** | Optional | The optional AsAt Override to use for performing valuations in the Valuation Point. Defaults to QueryAsAt. |
| **apply_deemed_disposals** | [List[DeemedDisposalSelection]](DeemedDisposalSelection.md) | Optional | The deemed disposal definitions the Valuation Point applies, in the order they run, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none. |
| **properties** | [Dict[str, ModelProperty]](ModelProperty.md) | Optional | The properties for the Calendar Entry. These will be from the &#39;ClosedPeriod&#39; domain. |
| **version** | [Version](Version.md) | Required | *No description available.* |
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested asAt datetime. |
| **leader_nav_type_code** | **str** | Optional | The code of the Nav Type that this Nav Type will follow when set. |
| **date_of_last_pca_scan** | **datetime** | Optional | The last date a PCA scan was conducted for a Valuation Point |
| **fund_calendar_entries_type** | **str** | Required | The type of the Calendar Entry. Available values: FinalisedValuationPoint, FundEstimateValuationPoint, FundBookmark. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FinalisedValuationPoint import FinalisedValuationPoint

instance = FinalisedValuationPoint(
    code="...",  # required — The unique code of the Valuation Point. The Valuation Point Code, together with the Fund Scope and Code, uniquely identifies a Valuation Point.
    finalised_from_variant="...",  # optional — The variant of the Estimate Valuation Point that was finalised to create the Finalised Valuation Point.
    display_name="...",  # required — The name of the Fund Calendar entry.
    description="...",  # optional — A description for the Fund Calendar entry.
    nav_type_code="...",  # required — The navTypeCode of the Fund Calendar Entry. This is the code of the NAV type that this Calendar Entry is associated with.
    timeline_id=ResourceId(...),  # optional
    previous_entry=PreviousFundCalendarEntry(...),  # optional
    effective_at=datetime.now(),  # optional — The effective at of the Calendar Entry.
    as_at=datetime.now(),  # required — The asAt datetime for the Calendar Entry.
    entry_type="...",  # required — The type of the Fund Calendar Entry. Available values: FinalisedValuationPoint, FundEstimateValuationPoint, FundBookmark.
    status="...",  # optional — The status of the Fund Calendar Entry. Can be &#39;Estimate&#39;, &#39;Unofficial&#39;, &#39;Final&#39; or, on a back-filled follower Nav Type&#39;s reporting-from point, &#39;Initialising&#39;.
    apply_clear_down=True,  # required — Set to true if that closed period should have the clear down applied.
    holdings_as_at_override=datetime.now(),  # optional — The optional AsAt Override to use for building holdings in the Valuation Point. Defaults to QueryAsAt.
    valuations_as_at_override=datetime.now(),  # optional — The optional AsAt Override to use for performing valuations in the Valuation Point. Defaults to QueryAsAt.
    apply_deemed_disposals=[],  # optional — The deemed disposal definitions the Valuation Point applies, in the order they run, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none.
    properties=ModelProperty(...),  # optional — The properties for the Calendar Entry. These will be from the &#39;ClosedPeriod&#39; domain.
    version=Version(...),  # required
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested asAt datetime.
    leader_nav_type_code="...",  # optional — The code of the Nav Type that this Nav Type will follow when set.
    date_of_last_pca_scan=datetime.now(),  # optional — The last date a PCA scan was conducted for a Valuation Point
    fund_calendar_entries_type="..."  # required — The type of the Calendar Entry. Available values: FinalisedValuationPoint, FundEstimateValuationPoint, FundBookmark.
)
```

- [ResourceId](ResourceId.md)
- [PreviousFundCalendarEntry](PreviousFundCalendarEntry.md)
- [DeemedDisposalSelection](DeemedDisposalSelection.md) — used in `apply_deemed_disposals`
- [ModelProperty](ModelProperty.md) — used in `properties`
- [Version](Version.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


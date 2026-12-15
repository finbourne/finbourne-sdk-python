# ValuationPointDataResponse

The Valuation Point Data Response for the Fund and specified date.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. |
| **type** | **str** | Required | The Type of the associated Diary Entry (&#39;PeriodBoundary&#39;,&#39;ValuationPoint&#39;,&#39;Other&#39; or &#39;Adhoc&#39; when a diary entry wasn&#39;t used). Available values: PeriodBoundary, ValuationPoint, Other, Adhoc. |
| **status** | **str** | Required | The status of a Diary Entry of Type &#39;ValuationPoint&#39;. Defaults to &#39;Estimate&#39; when upserting a diary entry, moves to &#39;Candidate&#39; or &#39;Final&#39; when a ValuationPoint is accepted, and &#39;Final&#39; when it is finalised.  The status of a Diary Entry becomes &#39;Unofficial&#39; when a diary entry wasn&#39;t used. Available values: Undefined, Estimate, Final, Candidate, Rejected, Initialising, Unofficial. |
| **fund_details** | [FundDetails](FundDetails.md) | Required | *No description available.* |
| **fund_valuation_point_data** | [FundValuationPointData](FundValuationPointData.md) | Required | *No description available.* |
| **share_class_data** | [List[ShareClassData]](ShareClassData.md) | Required | The data for all share classes in fund. Share classes are identified by their short codes. |
| **valuation_point_code** | **str** | Optional | The code of the valuation point. |
| **previous_valuation_point_code** | **str** | Optional | The code of the previous valuation point. |
| **apportionment_results** | [List[ApportionmentBreakdown]](ApportionmentBreakdown.md) | Optional | The apportionment results for the valuation point: one fund-level entry plus one entry per allocation group. Empty for a non-unitised fund, which has nothing to apportion. |
| **bucket_set_results** | [List[BucketSetResult]](BucketSetResult.md) | Optional | The bucket set results for the valuation point: for each bucket set, the per-node (fund and share class) buckets and NAV. A non-unitised fund has a fund node only. |
| **staged_modifications** | [StagedModificationsInfo](StagedModificationsInfo.md) | Optional | *No description available.* |
| **is_backfilled** | **bool** | Optional | Set to True if the Valuation Point has backfilled bucket set results, False otherwise. |
| **apply_clear_down** | **bool** | Optional | Set to True if the Valuation Point applies a clear down, False otherwise. The Valuation Point shows its bucket values before the clear down, and the next Valuation Point opens from the balances after it. |
| **diagnostics** | [List[ValuationPointDiagnostic]](ValuationPointDiagnostic.md) | Optional | Findings made while striking the valuation point that did not stop it but should be looked at, such as a fund structure holder whose declared sharing percentage in a member has drifted from the share its contributions make of that member&#39;s capital, or fees that failed to strike. Absent when there are none. |
| **bucket_set_seeds** | [List[BucketSetSeed]](BucketSetSeed.md) | Optional | The bucket set seeds set on the Valuation Point, when the request resolved to the Valuation Point itself. Null when it has none. |
| **partner_interest_shares** | [List[PartnerInterestShare]](PartnerInterestShare.md) | Optional | How each partner interest (LP, GP or carry) this fund holds in a partnership-enabled fund structure member flowed when the valuation point was struck: from the member&#39;s booked partner allocation to the holder&#39;s line, from a dry run of it while the member has not booked, at a provisional share of committed capital while the member cannot be allocated, or at the sharing percentage the fund structure edge declares. Absent when the fund holds none. |
| **apply_deemed_disposals** | [List[DeemedDisposalSelection]](DeemedDisposalSelection.md) | Optional | The deemed disposal definitions the Valuation Point applies, in the order they run, when the request resolved to the Valuation Point itself, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none. |
| **next_period_apportionment** | [NextPeriodApportionment](NextPeriodApportionment.md) | Optional | *No description available.* |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ValuationPointDataResponse import ValuationPointDataResponse

instance = ValuationPointDataResponse(
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime.
    type="...",  # required — The Type of the associated Diary Entry (&#39;PeriodBoundary&#39;,&#39;ValuationPoint&#39;,&#39;Other&#39; or &#39;Adhoc&#39; when a diary entry wasn&#39;t used). Available values: PeriodBoundary, ValuationPoint, Other, Adhoc.
    status="...",  # required — The status of a Diary Entry of Type &#39;ValuationPoint&#39;. Defaults to &#39;Estimate&#39; when upserting a diary entry, moves to &#39;Candidate&#39; or &#39;Final&#39; when a ValuationPoint is accepted, and &#39;Final&#39; when it is finalised.  The status of a Diary Entry becomes &#39;Unofficial&#39; when a diary entry wasn&#39;t used. Available values: Undefined, Estimate, Final, Candidate, Rejected, Initialising, Unofficial.
    fund_details=FundDetails(...),  # required
    fund_valuation_point_data=FundValuationPointData(...),  # required
    share_class_data=[],  # required — The data for all share classes in fund. Share classes are identified by their short codes.
    valuation_point_code="...",  # optional — The code of the valuation point.
    previous_valuation_point_code="...",  # optional — The code of the previous valuation point.
    apportionment_results=[],  # optional — The apportionment results for the valuation point: one fund-level entry plus one entry per allocation group. Empty for a non-unitised fund, which has nothing to apportion.
    bucket_set_results=[],  # optional — The bucket set results for the valuation point: for each bucket set, the per-node (fund and share class) buckets and NAV. A non-unitised fund has a fund node only.
    staged_modifications=StagedModificationsInfo(...),  # optional
    is_backfilled=True,  # optional — Set to True if the Valuation Point has backfilled bucket set results, False otherwise.
    apply_clear_down=True,  # optional — Set to True if the Valuation Point applies a clear down, False otherwise. The Valuation Point shows its bucket values before the clear down, and the next Valuation Point opens from the balances after it.
    diagnostics=[],  # optional — Findings made while striking the valuation point that did not stop it but should be looked at, such as a fund structure holder whose declared sharing percentage in a member has drifted from the share its contributions make of that member&#39;s capital, or fees that failed to strike. Absent when there are none.
    bucket_set_seeds=[],  # optional — The bucket set seeds set on the Valuation Point, when the request resolved to the Valuation Point itself. Null when it has none.
    partner_interest_shares=[],  # optional — How each partner interest (LP, GP or carry) this fund holds in a partnership-enabled fund structure member flowed when the valuation point was struck: from the member&#39;s booked partner allocation to the holder&#39;s line, from a dry run of it while the member has not booked, at a provisional share of committed capital while the member cannot be allocated, or at the sharing percentage the fund structure edge declares. Absent when the fund holds none.
    apply_deemed_disposals=[],  # optional — The deemed disposal definitions the Valuation Point applies, in the order they run, when the request resolved to the Valuation Point itself, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none.
    next_period_apportionment=NextPeriodApportionment(...),  # optional
    links=[]  # optional
)
```

- [FundDetails](FundDetails.md)
- [FundValuationPointData](FundValuationPointData.md)
- [ShareClassData](ShareClassData.md) — used in `share_class_data`
- [ApportionmentBreakdown](ApportionmentBreakdown.md) — used in `apportionment_results`
- [BucketSetResult](BucketSetResult.md) — used in `bucket_set_results`
- [StagedModificationsInfo](StagedModificationsInfo.md)
- [ValuationPointDiagnostic](ValuationPointDiagnostic.md) — used in `diagnostics`
- [BucketSetSeed](BucketSetSeed.md) — used in `bucket_set_seeds`
- [PartnerInterestShare](PartnerInterestShare.md) — used in `partner_interest_shares`
- [DeemedDisposalSelection](DeemedDisposalSelection.md) — used in `apply_deemed_disposals`
- [NextPeriodApportionment](NextPeriodApportionment.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


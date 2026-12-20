# WithholdingTaxConfiguration

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. |
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **anomaly_dataset** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **main_dataset** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **source_priority** | **List[str]** | Optional | The rule sources in priority order, most preferred first. Optional: a single-source customer configures none and loads its rate rows without a ruleSource, in which case no source filter is applied and specificity alone decides. |
| **value_sources** | [List[WithholdingTaxValueSource]](WithholdingTaxValueSource.md) | Optional | One declaration per customer-defined matching dimension across both datasets, naming where the engine reads that dimension&#39;s value from. A dataset column name cannot imply a storage location, so a declaration is required for every customer dimension: an unmapped dimension is never supplied by the matching request, so no row ever matches on it and the customer silently gets a broader rate than they configured. No declaration is required for taxCountry or profileType, which the engine fills from the waterfall, nor for ruleSource, which is compared against SourcePriority. |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **claim_deadline_dataset** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **default_review_team** | **str** | Optional | The team that owns a new withholding tax reclaim review. Optional. A team is a label of at most 64 characters. It starts with a letter or a digit, and after that it has only letters, digits, single spaces and the characters &amp; . _ - ( ). A letter or a digit can carry combining marks, such as an accent written as a separate mark. A name cannot end with a space, and characters above U+FFFF are not accepted. |
| **other_review_teams** | **List[str]** | Optional | The other teams that a withholding tax reclaim review can be assigned to. Optional, and at most 50. Each name keeps the rules of the default review team&#39;s name. They need a default review team, and no team may appear twice across the two, whatever the case of its letters or the form of its accents. |
| **de_minimis_cut_off_dataset** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxConfiguration import WithholdingTaxConfiguration

instance = WithholdingTaxConfiguration(
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime.
    id=ResourceId(...),  # required
    anomaly_dataset=ResourceId(...),  # required
    main_dataset=ResourceId(...),  # required
    source_priority=,  # optional — The rule sources in priority order, most preferred first. Optional: a single-source customer configures none and loads its rate rows without a ruleSource, in which case no source filter is applied and specificity alone decides.
    value_sources=[],  # optional — One declaration per customer-defined matching dimension across both datasets, naming where the engine reads that dimension&#39;s value from. A dataset column name cannot imply a storage location, so a declaration is required for every customer dimension: an unmapped dimension is never supplied by the matching request, so no row ever matches on it and the customer silently gets a broader rate than they configured. No declaration is required for taxCountry or profileType, which the engine fills from the waterfall, nor for ruleSource, which is compared against SourcePriority.
    version=Version(...),  # optional
    claim_deadline_dataset=ResourceId(...),  # optional
    default_review_team="...",  # optional — The team that owns a new withholding tax reclaim review. Optional. A team is a label of at most 64 characters. It starts with a letter or a digit, and after that it has only letters, digits, single spaces and the characters &amp; . _ - ( ). A letter or a digit can carry combining marks, such as an accent written as a separate mark. A name cannot end with a space, and characters above U+FFFF are not accepted.
    other_review_teams=,  # optional — The other teams that a withholding tax reclaim review can be assigned to. Optional, and at most 50. Each name keeps the rules of the default review team&#39;s name. They need a default review team, and no team may appear twice across the two, whatever the case of its letters or the form of its accents.
    de_minimis_cut_off_dataset=ResourceId(...),  # optional
    links=[]  # optional
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [WithholdingTaxValueSource](WithholdingTaxValueSource.md) — used in `value_sources`
- [Version](Version.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


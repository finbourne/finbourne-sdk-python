# FundConfiguration

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. |
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **display_name** | **str** | Optional | The name of the FundConfiguration. |
| **description** | **str** | Optional | A description for the FundConfiguration. |
| **dealing_filters** | [List[ComponentFilter]](ComponentFilter.md) | Optional | The set of filters used to decide which JE lines are included in the dealing. |
| **pnl_filters** | [List[ComponentFilter]](ComponentFilter.md) | Optional | The set of filters used to decide which JE lines are included in the PnL. |
| **back_out_filters** | [List[ComponentFilter]](ComponentFilter.md) | Optional | The set of filters used to decide which JE lines are included in the back outs. |
| **external_fee_filters** | [List[ExternalFeeComponentFilter]](ExternalFeeComponentFilter.md) | Optional | The set of filters used to decide which JE lines are used for inputting fees from an external source. |
| **properties** | [Dict[str, ModelProperty]](ModelProperty.md) | Optional | A set of properties for the Fund Configuration. |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **bucket_sets** | [List[BucketSetDefinition]](BucketSetDefinition.md) | Optional | The ordered set of component bucket set definitions for this fund configuration. Each bucket set defines how JE lines are grouped into buckets at VP finalisation. A change is refused while a Fee of a Fund that uses this fund configuration reads a bucket the change would remove, or would have it read from another bucket set. |
| **apportionment_bucket_set** | **str** | Optional | The code of the bucket set definition within this fund configuration that is designated as the apportionment bucket set. Must reference a BucketSetDefinition code within the BucketSets collection. Required when the fund configuration has bucket sets. |
| **apportionment_method_property** | [ApportionmentMethodProperty](ApportionmentMethodProperty.md) | Optional | *No description available.* |
| **partnership_accounting** | [PartnershipAccountingConfiguration](PartnershipAccountingConfiguration.md) | Optional | *No description available.* |
| **fund_terms** | [FundTerms](FundTerms.md) | Optional | *No description available.* |
| **closings** | [List[FundClosing]](FundClosing.md) | Optional | The register of fund closings (first close, subsequent closes, final close) for partnership funds using this configuration. |
| **split_mappings** | [List[SplitMapping]](SplitMapping.md) | Optional | How transactions are split into price components, by transaction class. Each mapping names the transaction classes it applies to, the bucket set whose per-unit values give the rates, and the buckets to split out. A transaction whose type requests a split but whose class has no mapping is not split. |
| **bucket_set_mappings** | **Dict[str, Optional[str]]** | Optional | Maps a usage that LUSID knows, for example UKCorporationTax, to the code of the bucket set on this FundConfiguration that serves it. |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FundConfiguration import FundConfiguration

instance = FundConfiguration(
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime.
    id=ResourceId(...),  # required
    display_name="...",  # optional — The name of the FundConfiguration.
    description="...",  # optional — A description for the FundConfiguration.
    dealing_filters=[],  # optional — The set of filters used to decide which JE lines are included in the dealing.
    pnl_filters=[],  # optional — The set of filters used to decide which JE lines are included in the PnL.
    back_out_filters=[],  # optional — The set of filters used to decide which JE lines are included in the back outs.
    external_fee_filters=[],  # optional — The set of filters used to decide which JE lines are used for inputting fees from an external source.
    properties=ModelProperty(...),  # optional — A set of properties for the Fund Configuration.
    version=Version(...),  # optional
    bucket_sets=[],  # optional — The ordered set of component bucket set definitions for this fund configuration. Each bucket set defines how JE lines are grouped into buckets at VP finalisation. A change is refused while a Fee of a Fund that uses this fund configuration reads a bucket the change would remove, or would have it read from another bucket set.
    apportionment_bucket_set="...",  # optional — The code of the bucket set definition within this fund configuration that is designated as the apportionment bucket set. Must reference a BucketSetDefinition code within the BucketSets collection. Required when the fund configuration has bucket sets.
    apportionment_method_property=ApportionmentMethodProperty(...),  # optional
    partnership_accounting=PartnershipAccountingConfiguration(...),  # optional
    fund_terms=FundTerms(...),  # optional
    closings=[],  # optional — The register of fund closings (first close, subsequent closes, final close) for partnership funds using this configuration.
    split_mappings=[],  # optional — How transactions are split into price components, by transaction class. Each mapping names the transaction classes it applies to, the bucket set whose per-unit values give the rates, and the buckets to split out. A transaction whose type requests a split but whose class has no mapping is not split.
    bucket_set_mappings=,  # optional — Maps a usage that LUSID knows, for example UKCorporationTax, to the code of the bucket set on this FundConfiguration that serves it.
    links=[]  # optional
)
```

- [ResourceId](ResourceId.md)
- [ComponentFilter](ComponentFilter.md) — used in `dealing_filters`
- [ComponentFilter](ComponentFilter.md) — used in `pnl_filters`
- [ComponentFilter](ComponentFilter.md) — used in `back_out_filters`
- [ExternalFeeComponentFilter](ExternalFeeComponentFilter.md) — used in `external_fee_filters`
- [ModelProperty](ModelProperty.md) — used in `properties`
- [Version](Version.md)
- [BucketSetDefinition](BucketSetDefinition.md) — used in `bucket_sets`
- [ApportionmentMethodProperty](ApportionmentMethodProperty.md)
- [PartnershipAccountingConfiguration](PartnershipAccountingConfiguration.md)
- [FundTerms](FundTerms.md)
- [FundClosing](FundClosing.md) — used in `closings`
- [SplitMapping](SplitMapping.md) — used in `split_mappings`
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


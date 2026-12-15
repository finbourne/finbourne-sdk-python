# SplitMapping

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **transaction_classes** | **List[str]** | Required | *No description available.* |
| **bucket_set** | **str** | Required | *No description available.* |
| **components** | **Dict[str, Optional[str]]** | Required | *No description available.* |
| **total_rate_rounding** | [SplitRateRounding](SplitRateRounding.md) | Optional | *No description available.* |
| **post_dilution_to_fund** | **bool** | Optional | *No description available.* |
| **variants** | **Dict[str, Optional[str]]** | Optional | *No description available.* |
| **post_rounding_to_fund** | **bool** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SplitMapping import SplitMapping

instance = SplitMapping(
    transaction_classes=,  # required
    bucket_set="...",  # required
    components=,  # required
    total_rate_rounding=SplitRateRounding(...),  # optional
    post_dilution_to_fund=True,  # optional
    variants=,  # optional
    post_rounding_to_fund=True  # optional
)
```

- [SplitRateRounding](SplitRateRounding.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


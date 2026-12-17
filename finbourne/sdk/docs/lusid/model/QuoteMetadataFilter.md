# QuoteMetadataFilter

Restricts a market data rule to quotes whose metadata field holds a required value.  The rule reads the latest quote in its quote interval as usual. When that quote does not pass the filter,  the rule has found no quote and the next rule is tried.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **var_field** | **str** | Required | The name of a metadata field declared in the Quote market data field configuration.  The name is matched exactly, including case. |
| **operator** | **str** | Required | How the quote&#39;s value for the field is compared: &#39;eq&#39; requires it to equal Value, and &#39;in&#39; requires it  to equal one of Values. A quote with no value for the field does not match. |
| **value** | **str** | Optional | The required value when Operator is &#39;eq&#39;. Compared exactly, including case. Not given when Operator is &#39;in&#39;. |
| **values** | **List[str]** | Optional | The accepted values when Operator is &#39;in&#39;, at most 20. Compared exactly, including case. Not given when Operator is &#39;eq&#39;. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.QuoteMetadataFilter import QuoteMetadataFilter

instance = QuoteMetadataFilter(
    var_field="...",  # required — The name of a metadata field declared in the Quote market data field configuration.  The name is matched exactly, including case.
    operator="...",  # required — How the quote&#39;s value for the field is compared: &#39;eq&#39; requires it to equal Value, and &#39;in&#39; requires it  to equal one of Values. A quote with no value for the field does not match.
    value="...",  # optional — The required value when Operator is &#39;eq&#39;. Compared exactly, including case. Not given when Operator is &#39;in&#39;.
    values=  # optional — The accepted values when Operator is &#39;in&#39;, at most 20. Compared exactly, including case. Not given when Operator is &#39;eq&#39;.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


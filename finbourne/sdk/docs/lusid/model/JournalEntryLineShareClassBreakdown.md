# JournalEntryLineShareClassBreakdown

The apportionment from overall fund level journal entry Line to the share class.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **short_code** | **str** | Optional | The share class identifier. |
| **apportionment_factor** | **float** | Optional | The share of the journal entry line attributed to the share class: its capital ratio on a fund level line, its allocation group factor on a group line, or 1 on a line of the share class&#39;s own. |
| **local_value** | **float** | Optional | This journal entry line&#39;s local value amount after apportionment is applied. |
| **base_value** | **float** | Optional | This journal entry line&#39;s base value amount after apportionment is applied |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.JournalEntryLineShareClassBreakdown import JournalEntryLineShareClassBreakdown

instance = JournalEntryLineShareClassBreakdown(
    short_code="...",  # optional — The share class identifier.
    apportionment_factor=0.0,  # optional — The share of the journal entry line attributed to the share class: its capital ratio on a fund level line, its allocation group factor on a group line, or 1 on a line of the share class&#39;s own.
    local_value=0.0,  # optional — This journal entry line&#39;s local value amount after apportionment is applied.
    base_value=0.0  # optional — This journal entry line&#39;s base value amount after apportionment is applied
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


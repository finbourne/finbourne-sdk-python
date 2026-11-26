# CorrectPostingModuleRuleVersionRequest

The corrected content of one version of a Posting Rule. The version keeps its rule identifier and version number.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **general_ledger_account_code** | **str** | Required | The general ledger account this version of the rule posts the Activity credit or debit to. |
| **rule_filter** | **str** | Required | The filter syntax for this version of the rule. See https://support.lusid.com/docs/assigning-economic-activity-to-general-ledger-accounts-using-posting-rules for more information on filter syntax. |
| **effective_from** | **datetime** | Optional | The inclusive accounting date from which this version of the rule applies. If not set, it applies from the beginning of time. |
| **effective_until** | **datetime** | Optional | The exclusive accounting date until which this version of the rule applies. If not set, it applies until the end of time. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.CorrectPostingModuleRuleVersionRequest import CorrectPostingModuleRuleVersionRequest

instance = CorrectPostingModuleRuleVersionRequest(
    general_ledger_account_code="...",  # required — The general ledger account this version of the rule posts the Activity credit or debit to.
    rule_filter="...",  # required — The filter syntax for this version of the rule. See https://support.lusid.com/docs/assigning-economic-activity-to-general-ledger-accounts-using-posting-rules for more information on filter syntax.
    effective_from=datetime.now(),  # optional — The inclusive accounting date from which this version of the rule applies. If not set, it applies from the beginning of time.
    effective_until=datetime.now()  # optional — The exclusive accounting date until which this version of the rule applies. If not set, it applies until the end of time.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


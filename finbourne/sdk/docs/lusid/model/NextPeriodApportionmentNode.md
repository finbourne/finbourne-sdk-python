# NextPeriodApportionmentNode

The factors for the fund, or for one allocation group within it, under its apportionment method.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **allocation_group_code** | **str** | Optional | The allocation group the factors split within. Absent for the fund&#39;s own factors. |
| **apportionment_method** | **str** | Required | The property key of the apportionment method the factors were calculated by. The fund&#39;s own factors are always prior NAV plus dealing. |
| **members** | [List[NextPeriodApportionmentMember]](NextPeriodApportionmentMember.md) | Required | Each share class&#39;s factor, with the opening NAV and dealing it comes from where the method splits by them. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.NextPeriodApportionmentNode import NextPeriodApportionmentNode

instance = NextPeriodApportionmentNode(
    allocation_group_code="...",  # optional — The allocation group the factors split within. Absent for the fund&#39;s own factors.
    apportionment_method="...",  # required — The property key of the apportionment method the factors were calculated by. The fund&#39;s own factors are always prior NAV plus dealing.
    members=[]  # required — Each share class&#39;s factor, with the opening NAV and dealing it comes from where the method splits by them.
)
```

- [NextPeriodApportionmentMember](NextPeriodApportionmentMember.md) — used in `members`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


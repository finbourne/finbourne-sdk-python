# ProvisioningRoles

How users signing in through the identity provider are assigned roles
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **action** | **str** | Required | How roles are assigned. One of \&quot;None\&quot; (roles are not assigned on sign in), \&quot;FromSamlAttribute\&quot; (roles are taken from the SAML attribute named by sourceAttribute) or \&quot;FixedAssignment\&quot; (every user is assigned the roles in assignments) |
| **source_attribute** | **str** | Optional | The name of the SAML attribute containing the roles to assign. Only used when the action is \&quot;FromSamlAttribute\&quot; |
| **assignments** | **List[str]** | Optional | The ids of the roles assigned to every user. Required when the action is \&quot;FixedAssignment\&quot; and not allowed otherwise |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.ProvisioningRoles import ProvisioningRoles

instance = ProvisioningRoles(
    action="...",  # required — How roles are assigned. One of \&quot;None\&quot; (roles are not assigned on sign in), \&quot;FromSamlAttribute\&quot; (roles are taken from the SAML attribute named by sourceAttribute) or \&quot;FixedAssignment\&quot; (every user is assigned the roles in assignments)
    source_attribute="...",  # optional — The name of the SAML attribute containing the roles to assign. Only used when the action is \&quot;FromSamlAttribute\&quot;
    assignments=  # optional — The ids of the roles assigned to every user. Required when the action is \&quot;FixedAssignment\&quot; and not allowed otherwise
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


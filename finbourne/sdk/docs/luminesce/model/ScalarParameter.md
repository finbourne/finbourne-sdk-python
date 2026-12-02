# ScalarParameter

Describes a scalar parameter as defined in the SQL
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **name** | **str** | Required | Name of the scalar parameter |
| **type** | [DataType](DataType.md) | Required | *No description available.* |
| **value** | **object** | Optional | the default value of the parameter |
| **value_options** | **List[object]** | Optional | Values of the parameter listed as being available for choosing from. |
| **value_options_columns** | **List[str]** | Optional | Names of the columns describing each of ValueOptions, where ParameterValueOptionsQuery gave more than the one column of values (otherwise unset). The value is always the first column, these the up to 5 after it. |
| **value_options_details** | **List[List[object]]** | Optional | What describes each of ValueOptions (in the same order), one value per ValueOptionsColumns: e.g. the name of what an id is the id of, for showing as the option rather than (or as well as) the id itself. Unset when ValueOptionsColumns is. |
| **value_must_be_from_options** | **bool** | Optional | Must Value be one of ValueOptions (if any)? |
| **allows_multiple_values** | **bool** | Optional | May the parameter be given several values (chosen from ValueOptions, if ValueMustBeFromOptions): set only when it may, as &#x60;true&#x60;. They are given as a JSON array, e.g. &#x60;[2, 3, 7]&#x60; or &#x60;[\&quot;a\&quot;, \&quot;b\&quot;]&#x60;; any other value is just the one, and &#x60;[]&#x60; is none. |
| **parameter_value_options_query** | **str** | Optional | SQL that might have been used for generating the options list |
| **parameter_value_options_query_error** | **str** | Optional | Error generated but executing ParameterValueOptionsQuery, if any |
| **depends_on** | **List[str]** | Optional | Names of the other scalar parameters that ParameterValueOptionsQuery refers to (none if it refers to none). Until values for all of them are given, it is not run and ValueOptions remains unset. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.luminesce.models.ScalarParameter import ScalarParameter

instance = ScalarParameter(
    name="...",  # required — Name of the scalar parameter
    type=DataType(...),  # required
    value=,  # optional — the default value of the parameter
    value_options=,  # optional — Values of the parameter listed as being available for choosing from.
    value_options_columns=,  # optional — Names of the columns describing each of ValueOptions, where ParameterValueOptionsQuery gave more than the one column of values (otherwise unset). The value is always the first column, these the up to 5 after it.
    value_options_details=,  # optional — What describes each of ValueOptions (in the same order), one value per ValueOptionsColumns: e.g. the name of what an id is the id of, for showing as the option rather than (or as well as) the id itself. Unset when ValueOptionsColumns is.
    value_must_be_from_options=True,  # optional — Must Value be one of ValueOptions (if any)?
    allows_multiple_values=True,  # optional — May the parameter be given several values (chosen from ValueOptions, if ValueMustBeFromOptions): set only when it may, as &#x60;true&#x60;. They are given as a JSON array, e.g. &#x60;[2, 3, 7]&#x60; or &#x60;[\&quot;a\&quot;, \&quot;b\&quot;]&#x60;; any other value is just the one, and &#x60;[]&#x60; is none.
    parameter_value_options_query="...",  # optional — SQL that might have been used for generating the options list
    parameter_value_options_query_error="...",  # optional — Error generated but executing ParameterValueOptionsQuery, if any
    depends_on=  # optional — Names of the other scalar parameters that ParameterValueOptionsQuery refers to (none if it refers to none). Until values for all of them are given, it is not run and ValueOptions remains unset.
)
```

- [DataType](DataType.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


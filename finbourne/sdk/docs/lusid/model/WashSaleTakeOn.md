# WashSaleTakeOn

What a tax-lot taken on by a portfolio elected into the UsWashSales loss deferral regime already carries under  the US wash sale rule: the disallowed losses sitting in its shares and the date their holding period runs from
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **adjustment** | **float** | Required | *No description available.* |
| **holding_start_date** | **datetime** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WashSaleTakeOn import WashSaleTakeOn

instance = WashSaleTakeOn(
    adjustment=0.0,  # required
    holding_start_date=datetime.now()  # optional
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


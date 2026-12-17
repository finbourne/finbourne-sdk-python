# lusid.CompositePortfoliosApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**change_composite_portfolio_membership**](CompositePortfoliosApi.md#change_composite_portfolio_membership) | **POST** /api/api/compositeportfolios/{scope}/{code}/constituents | [EXPERIMENTAL] ChangeCompositePortfolioMembership: Change composite portfolio membership
[**create_composite_portfolio**](CompositePortfoliosApi.md#create_composite_portfolio) | **POST** /api/api/compositeportfolios/{scope} | [EXPERIMENTAL] CreateCompositePortfolio: Create composite portfolio


### Example

```python
from finbourne.sdk.exceptions import ApiException
from finbourne.sdk.extensions.configuration_options import ConfigurationOptions
from finbourne.sdk.services.lusid.models import *

from finbourne.sdk.extensions import (
  SyncApiClientFactory
)

from finbourne.sdk.services.lusid.api.composite_portfolios_api import CompositePortfoliosApi

# opts = ConfigurationOptions()
# opts.total_timeout_ms = 30_000

# uncomment the below to use an api client factory with overrides
# api_client_factory = SyncApiClientFactory(opts=opts)

api_client_factory = SyncApiClientFactory()
api_instance = api_client_factory.build(CompositePortfoliosApi)
```

---

# **change_composite_portfolio_membership**
> PortfolioWithWarnings changeCompositePortfolioMembership = change_composite_portfolio_membership(scope, code, change_composite_portfolio_membership_request=change_composite_portfolio_membership_request)

[EXPERIMENTAL] ChangeCompositePortfolioMembership: Change composite portfolio membership

Add a constituent to a composite portfolio from a date, or end a constituent's membership at a date. Supply  FromDate, or neither date, to add the constituent from that date or from its creation date. Supply ToDate  alone to end the constituent's open membership at that date. FromDate and ToDate must not be supplied  together.

### Example

```python
api_instance = api_client_factory.build(CompositePortfoliosApi)
scope = 'scope_example' # str
code = 'code_example' # str
change_composite_portfolio_membership_request = ChangeCompositePortfolioMembershipRequest()
api_response = api_instance.change_composite_portfolio_membership(scope, code, change_composite_portfolio_membership_request=change_composite_portfolio_membership_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the composite portfolio. | [required] 
 **code** | **str**| The code of the composite portfolio. Together with the scope this uniquely identifies              the composite portfolio. | [required] 
 **change_composite_portfolio_membership_request** | [**ChangeCompositePortfolioMembershipRequest**](../model/ChangeCompositePortfolioMembershipRequest.md)| The membership change to apply. | [optional] 

### Return type

[**PortfolioWithWarnings**](../model/PortfolioWithWarnings.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The composite portfolio with its membership changed, and any warnings about its configuration |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

---

# **create_composite_portfolio**
> PortfolioWithWarnings createCompositePortfolio = create_composite_portfolio(scope, create_composite_portfolio_request=create_composite_portfolio_request)

[EXPERIMENTAL] CreateCompositePortfolio: Create composite portfolio

Create a composite portfolio from a set of constituent portfolios. Every constituent must be a transaction  portfolio or a derived transaction portfolio, and must share the base currency of the composite portfolio.

### Example

```python
api_instance = api_client_factory.build(CompositePortfoliosApi)
scope = 'scope_example' # str
create_composite_portfolio_request = CreateCompositePortfolioRequest()
api_response = api_instance.create_composite_portfolio(scope, create_composite_portfolio_request=create_composite_portfolio_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope in which to create the composite portfolio. | [required] 
 **create_composite_portfolio_request** | [**CreateCompositePortfolioRequest**](../model/CreateCompositePortfolioRequest.md)| The definition of the composite portfolio. | [optional] 

### Return type

[**PortfolioWithWarnings**](../model/PortfolioWithWarnings.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created composite portfolio, with populated id, and any warnings about its configuration |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)


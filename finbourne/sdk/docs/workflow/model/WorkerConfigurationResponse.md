# WorkerConfigurationResponse

Readonly information about how the worker should be executed

## oneOf Type

`WorkerConfigurationResponse` can be one of the following types:

* [CreateEstimateValuationPointResponse](./CreateEstimateValuationPointResponse.md)
* [FailResponse](./FailResponse.md)
* [GroupReconciliationResponse](./GroupReconciliationResponse.md)
* [HealthCheckResponse](./HealthCheckResponse.md)
* [HorizonIntegrationResponse](./HorizonIntegrationResponse.md)
* [InstantiateRecResponse](./InstantiateRecResponse.md)
* [LibraryResponse](./LibraryResponse.md)
* [LuminesceMultiQueryResponse](./LuminesceMultiQueryResponse.md)
* [LuminesceViewResponse](./LuminesceViewResponse.md)
* [LusidEntityDataQualityCheckResponse](./LusidEntityDataQualityCheckResponse.md)
* [PortfolioHoldingDataQualityCheckResponse](./PortfolioHoldingDataQualityCheckResponse.md)
* [PortfolioTransactionDataQualityCheckResponse](./PortfolioTransactionDataQualityCheckResponse.md)
* [ProcessingGroupMembersDueResponse](./ProcessingGroupMembersDueResponse.md)
* [SchedulerJobResponse](./SchedulerJobResponse.md)
* [SleepResponse](./SleepResponse.md)
* [StructuredResultDataQualityCheckResponse](./StructuredResultDataQualityCheckResponse.md)

## Usage

### Creating from a compatible type

```python
from finbourne.sdk.services.workflow.models.WorkerConfigurationResponse import WorkerConfigurationResponse

# Construct using any of the compatible types above
create_estimate_valuation_point_response_instance = workflow.models.create_estimate_valuation_point_response.CreateEstimateValuationPointResponse(
                        type = 'CreateEstimateValuationPoint', )

instance = WorkerConfigurationResponse(create_estimate_valuation_point_response_instance)
```

## Related Models

- [CreateEstimateValuationPointResponse](./CreateEstimateValuationPointResponse.md)
- [FailResponse](./FailResponse.md)
- [GroupReconciliationResponse](./GroupReconciliationResponse.md)
- [HealthCheckResponse](./HealthCheckResponse.md)
- [HorizonIntegrationResponse](./HorizonIntegrationResponse.md)
- [InstantiateRecResponse](./InstantiateRecResponse.md)
- [LibraryResponse](./LibraryResponse.md)
- [LuminesceMultiQueryResponse](./LuminesceMultiQueryResponse.md)
- [LuminesceViewResponse](./LuminesceViewResponse.md)
- [LusidEntityDataQualityCheckResponse](./LusidEntityDataQualityCheckResponse.md)
- [PortfolioHoldingDataQualityCheckResponse](./PortfolioHoldingDataQualityCheckResponse.md)
- [PortfolioTransactionDataQualityCheckResponse](./PortfolioTransactionDataQualityCheckResponse.md)
- [ProcessingGroupMembersDueResponse](./ProcessingGroupMembersDueResponse.md)
- [SchedulerJobResponse](./SchedulerJobResponse.md)
- [SleepResponse](./SleepResponse.md)
- [StructuredResultDataQualityCheckResponse](./StructuredResultDataQualityCheckResponse.md)

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


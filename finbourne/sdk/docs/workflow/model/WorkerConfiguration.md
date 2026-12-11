# WorkerConfiguration

Information about how the worker should be executed

## oneOf Type

`WorkerConfiguration` can be one of the following types:

* [CreateEstimateValuationPoint](./CreateEstimateValuationPoint.md)
* [Fail](./Fail.md)
* [GroupReconciliation](./GroupReconciliation.md)
* [HealthCheck](./HealthCheck.md)
* [HorizonIntegration](./HorizonIntegration.md)
* [InstantiateRec](./InstantiateRec.md)
* [LuminesceMultiQuery](./LuminesceMultiQuery.md)
* [LuminesceView](./LuminesceView.md)
* [LusidEntityDataQualityCheck](./LusidEntityDataQualityCheck.md)
* [PortfolioHoldingDataQualityCheck](./PortfolioHoldingDataQualityCheck.md)
* [PortfolioTransactionDataQualityCheck](./PortfolioTransactionDataQualityCheck.md)
* [ProcessingGroupMembersDue](./ProcessingGroupMembersDue.md)
* [SchedulerJob](./SchedulerJob.md)
* [Sleep](./Sleep.md)
* [StructuredResultDataQualityCheck](./StructuredResultDataQualityCheck.md)

## Usage

### Creating from a compatible type

```python
from finbourne.sdk.services.workflow.models.WorkerConfiguration import WorkerConfiguration

# Construct using any of the compatible types above
create_estimate_valuation_point_instance = workflow.models.create_estimate_valuation_point.CreateEstimateValuationPoint(
                        type = 'CreateEstimateValuationPoint', )

instance = WorkerConfiguration(create_estimate_valuation_point_instance)
```

## Related Models

- [CreateEstimateValuationPoint](./CreateEstimateValuationPoint.md)
- [Fail](./Fail.md)
- [GroupReconciliation](./GroupReconciliation.md)
- [HealthCheck](./HealthCheck.md)
- [HorizonIntegration](./HorizonIntegration.md)
- [InstantiateRec](./InstantiateRec.md)
- [LuminesceMultiQuery](./LuminesceMultiQuery.md)
- [LuminesceView](./LuminesceView.md)
- [LusidEntityDataQualityCheck](./LusidEntityDataQualityCheck.md)
- [PortfolioHoldingDataQualityCheck](./PortfolioHoldingDataQualityCheck.md)
- [PortfolioTransactionDataQualityCheck](./PortfolioTransactionDataQualityCheck.md)
- [ProcessingGroupMembersDue](./ProcessingGroupMembersDue.md)
- [SchedulerJob](./SchedulerJob.md)
- [Sleep](./Sleep.md)
- [StructuredResultDataQualityCheck](./StructuredResultDataQualityCheck.md)

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)


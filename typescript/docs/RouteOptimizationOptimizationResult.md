
# RouteOptimizationOptimizationResult

The current result of the optimization.

## Properties

Name | Type
------------ | -------------
`id` | string
`revisionId` | string
`parentRevisionId` | string
`metadata` | [RouteOptimizationOptimizationResultMetadata](RouteOptimizationOptimizationResultMetadata.md)
`status` | [RouteOptimizationOptimizationStatus](RouteOptimizationOptimizationStatus.md)
`routes` | [Array&lt;RouteOptimizationRoute&gt;](RouteOptimizationRoute.md)
`violations` | [Array&lt;RouteOptimizationViolation&gt;](RouteOptimizationViolation.md)
`resources` | [Array&lt;RouteOptimizationAssignedResource&gt;](RouteOptimizationAssignedResource.md)
`metrics` | [RouteOptimizationMetrics](RouteOptimizationMetrics.md)
`unscheduledOrders` | [Array&lt;RouteOptimizationUnscheduledOrder&gt;](RouteOptimizationUnscheduledOrder.md)
`error` | Error
`warnings` | [Array&lt;RouteOptimizationWarning&gt;](RouteOptimizationWarning.md)

## Example

```typescript
import type { RouteOptimizationOptimizationResult } from ''

// TODO: Update the object below with actual values
const example = {
  "id": acde070d-8c4c-4f0d-9d8a-162843c10333,
  "revisionId": acde070d-8c4c-4f0d-9d8a-162843c10333,
  "parentRevisionId": 5f0c3b6e-2a4d-4e8b-9c1f-7d2e8a9b4c61,
  "metadata": null,
  "status": null,
  "routes": null,
  "violations": null,
  "resources": null,
  "metrics": null,
  "unscheduledOrders": null,
  "error": null,
  "warnings": null,
} satisfies RouteOptimizationOptimizationResult

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOptimizationResult
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



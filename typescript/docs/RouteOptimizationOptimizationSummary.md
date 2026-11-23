
# RouteOptimizationOptimizationSummary

A summary representation of an optimization.

## Properties

Name | Type
------------ | -------------
`id` | string
`revisionId` | string
`status` | [RouteOptimizationOptimizationStatus](RouteOptimizationOptimizationStatus.md)
`metrics` | [RouteOptimizationMetrics](RouteOptimizationMetrics.md)
`request` | [RouteOptimizationRequestSummary](RouteOptimizationRequestSummary.md)
`metadata` | [RouteOptimizationOptimizationResultMetadata](RouteOptimizationOptimizationResultMetadata.md)

## Example

```typescript
import type { RouteOptimizationOptimizationSummary } from ''

// TODO: Update the object below with actual values
const example = {
  "id": acde070d-8c4c-4f0d-9d8a-162843c10333,
  "revisionId": acde070d-8c4c-4f0d-9d8a-162843c10333,
  "status": null,
  "metrics": null,
  "request": null,
  "metadata": null,
} satisfies RouteOptimizationOptimizationSummary

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOptimizationSummary
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



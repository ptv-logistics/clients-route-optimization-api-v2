
# RouteOptimizationRevisionSummary

A summary representation of a revision.

## Properties

Name | Type
------------ | -------------
`id` | string
`description` | string
`parentRevisionId` | string
`status` | [RouteOptimizationOptimizationStatus](RouteOptimizationOptimizationStatus.md)
`metrics` | [RouteOptimizationMetrics](RouteOptimizationMetrics.md)
`metadata` | [RouteOptimizationRevisionResultMetadata](RouteOptimizationRevisionResultMetadata.md)
`operation` | [RouteOptimizationRevisionOperation](RouteOptimizationRevisionOperation.md)

## Example

```typescript
import type { RouteOptimizationRevisionSummary } from ''

// TODO: Update the object below with actual values
const example = {
  "id": acde070d-8c4c-4f0d-9d8a-162843c10333,
  "description": Customer cancelled,
  "parentRevisionId": acde070d-8c4c-4f0d-9d8a-162843c10333,
  "status": null,
  "metrics": null,
  "metadata": null,
  "operation": null,
} satisfies RouteOptimizationRevisionSummary

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRevisionSummary
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



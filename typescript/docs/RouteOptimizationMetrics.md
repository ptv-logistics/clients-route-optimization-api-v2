
# RouteOptimizationMetrics

Metrics providing insights into the result of the optimization.

## Properties

Name | Type
------------ | -------------
`numberOfScheduledOrders` | number
`numberOfUnscheduledOrders` | number
`numberOfRoutes` | number
`numberOfResources` | number
`totalCost` | number
`costs` | [RouteOptimizationResultCosts](RouteOptimizationResultCosts.md)
`totalDistance` | number
`totalDuration` | number

## Example

```typescript
import type { RouteOptimizationMetrics } from ''

// TODO: Update the object below with actual values
const example = {
  "numberOfScheduledOrders": 0,
  "numberOfUnscheduledOrders": 0,
  "numberOfRoutes": 97,
  "numberOfResources": 97,
  "totalCost": 12345,
  "costs": null,
  "totalDistance": 45678901,
  "totalDuration": 2179392,
} satisfies RouteOptimizationMetrics

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationMetrics
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)




# RouteOptimizationOptimizationProgressSample

A snapshot of optimization metrics at a specific point in time.

## Properties

Name | Type
------------ | -------------
`time` | Date
`metrics` | [RouteOptimizationMetrics](RouteOptimizationMetrics.md)

## Example

```typescript
import type { RouteOptimizationOptimizationProgressSample } from ''

// TODO: Update the object below with actual values
const example = {
  "time": 2023-10-03T12:30Z,
  "metrics": null,
} satisfies RouteOptimizationOptimizationProgressSample

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOptimizationProgressSample
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



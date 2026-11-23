
# RouteOptimizationStopTaskAggregation

Defines whether or not all tasks at this location should be aggregated and scheduled together in a single stop. Tasks that should be aggregated and cannot be outsourced will either be scheduled as a whole or not at all. Task aggregation does not affect tasks executed at a depot, since they are not bound to a single location. * `REQUIRED` - All tasks at this location should be aggregated and be executed within a single stop. * `OPTIONAL` - Tasks at this location may be distributed over multiple stops.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationStopTaskAggregation } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationStopTaskAggregation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationStopTaskAggregation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



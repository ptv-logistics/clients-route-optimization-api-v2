
# RouteOptimizationOrderSchedulability

Indicates whether the order can be scheduled by the optimization. * `IMPOSSIBLE` - The order cannot be scheduled. * `UNKNOWN` - The order may or may not be schedulable. The optimization has not yet been able to schedule the order on any route. * `POSSIBLE` - The order can be scheduled. The optimization has been able to schedule the order at least once.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationOrderSchedulability } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationOrderSchedulability

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderSchedulability
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



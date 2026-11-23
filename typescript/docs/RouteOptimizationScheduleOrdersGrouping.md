
# RouteOptimizationScheduleOrdersGrouping

A grouping constraint that all requested tasks must satisfy. * `SAME_ROUTE` - All requested tasks must be scheduled on the same route. * `CONSECUTIVE` - Requested tasks that are scheduled on the same route must be scheduled consecutively. The remaining tasks of their orders may be scheduled anywhere.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationScheduleOrdersGrouping } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationScheduleOrdersGrouping

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationScheduleOrdersGrouping
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



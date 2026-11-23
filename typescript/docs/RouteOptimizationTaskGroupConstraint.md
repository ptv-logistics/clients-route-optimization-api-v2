
# RouteOptimizationTaskGroupConstraint

Defines the constraint that applies to a task group. * `CONSECUTIVE` - Those tasks belonging to the task group that are scheduled on the same route must be scheduled consecutively. * `SAME_ROUTE` - All tasks belonging to the task group must be scheduled on the same route.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationTaskGroupConstraint } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationTaskGroupConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTaskGroupConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



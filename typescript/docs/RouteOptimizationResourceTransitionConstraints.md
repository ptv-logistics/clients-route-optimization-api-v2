
# RouteOptimizationResourceTransitionConstraints

Defines the constraints on how two consecutive routes using the same resource are connected. Consecutive routes of a resource do not need to be geographically connected: no time or distance is reserved for the resource to move from the end of one route to the start of the next, apart from the minimum duration below.

## Properties

Name | Type
------------ | -------------
`minimumDuration` | number

## Example

```typescript
import type { RouteOptimizationResourceTransitionConstraints } from ''

// TODO: Update the object below with actual values
const example = {
  "minimumDuration": 3600,
} satisfies RouteOptimizationResourceTransitionConstraints

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceTransitionConstraints
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



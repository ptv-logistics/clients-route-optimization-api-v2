
# RouteOptimizationRouteDurationPreference

Describes a preference towards a specific duration of the route.

## Properties

Name | Type
------------ | -------------
`importance` | number
`preferredDuration` | number

## Example

```typescript
import type { RouteOptimizationRouteDurationPreference } from ''

// TODO: Update the object below with actual values
const example = {
  "importance": 0.5,
  "preferredDuration": 28800,
} satisfies RouteOptimizationRouteDurationPreference

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRouteDurationPreference
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



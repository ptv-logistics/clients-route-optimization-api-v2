
# RouteOptimizationRoutingViolationStrategy

Defines how to handle segments prohibited by the profile. * `ALLOW` - Travelling on segments prohibited by the routing profile is permitted. These prohibited segments will only be used when no valid alternatives are available. * `DISALLOW` - Travelling on segments prohibited by the routing profile is not permitted.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationRoutingViolationStrategy } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationRoutingViolationStrategy

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRoutingViolationStrategy
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



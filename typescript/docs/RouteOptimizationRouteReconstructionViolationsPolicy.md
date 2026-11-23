
# RouteOptimizationRouteReconstructionViolationsPolicy

Defines the strategy for handling constraint violations detected during route reconstruction. * `RETAIN` - Orders causing constraint violations are kept on the route. The violations are reported in the optimization result. * `CLEANUP` - Orders causing constraint violations are removed from the route during reconstruction.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationRouteReconstructionViolationsPolicy } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationRouteReconstructionViolationsPolicy

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRouteReconstructionViolationsPolicy
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



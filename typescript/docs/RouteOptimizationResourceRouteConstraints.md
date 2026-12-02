
# RouteOptimizationResourceRouteConstraints

Defines the constraints that apply to each individual route the resource is assigned to. They are evaluated against the duration, the distance and the number of stops of every such route separately. When several resources are assigned to the same route, the constraints of each resource apply to that route, as do those of the vehicle if the route has one; the route has to satisfy all of them.

## Properties

Name | Type
------------ | -------------
`maximumDuration` | number
`maximumDrivingDuration` | number
`maximumDistance` | number
`maximumNumberOfStops` | number
`maximumTransportedLoads` | [Array&lt;RouteOptimizationLoad&gt;](RouteOptimizationLoad.md)

## Example

```typescript
import type { RouteOptimizationResourceRouteConstraints } from ''

// TODO: Update the object below with actual values
const example = {
  "maximumDuration": 28800,
  "maximumDrivingDuration": 28800,
  "maximumDistance": 100000,
  "maximumNumberOfStops": 10,
  "maximumTransportedLoads": null,
} satisfies RouteOptimizationResourceRouteConstraints

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceRouteConstraints
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



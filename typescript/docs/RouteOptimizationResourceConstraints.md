
# RouteOptimizationResourceConstraints

Defines constraints on the routes the resource is assigned to. These constraints span all of those routes, so it does not matter whether the resource is used on a single route or on several. The constraints that are evaluated against each route individually are grouped in `route`. Those that govern two consecutive routes are grouped in `transition`.

## Properties

Name | Type
------------ | -------------
`maximumVehicles` | number
`maximumRoutes` | number
`maximumTotalRouteDuration` | number
`route` | [RouteOptimizationResourceRouteConstraints](RouteOptimizationResourceRouteConstraints.md)
`transition` | [RouteOptimizationResourceTransitionConstraints](RouteOptimizationResourceTransitionConstraints.md)

## Example

```typescript
import type { RouteOptimizationResourceConstraints } from ''

// TODO: Update the object below with actual values
const example = {
  "maximumVehicles": 5,
  "maximumRoutes": 5,
  "maximumTotalRouteDuration": 3600,
  "route": null,
  "transition": null,
} satisfies RouteOptimizationResourceConstraints

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceConstraints
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



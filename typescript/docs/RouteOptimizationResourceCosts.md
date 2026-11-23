
# RouteOptimizationResourceCosts

Defines the costs for assigning the resource to routes. These costs only depend on this resource: when several resources are assigned to the same route, each of them charges its own costs for that route.

## Properties

Name | Type
------------ | -------------
`fixed` | number
`perHour` | number
`perKilometer` | number
`perVehicle` | number
`perRoute` | number
`unused` | number
`perLayover` | number
`overvehicles` | [Array&lt;RouteOptimizationOvervehicleCost&gt;](RouteOptimizationOvervehicleCost.md)
`overroutes` | [Array&lt;RouteOptimizationOverrouteCost&gt;](RouteOptimizationOverrouteCost.md)
`route` | [RouteOptimizationResourceRouteCosts](RouteOptimizationResourceRouteCosts.md)

## Example

```typescript
import type { RouteOptimizationResourceCosts } from ''

// TODO: Update the object below with actual values
const example = {
  "fixed": 102.5,
  "perHour": 0.5,
  "perKilometer": 0.5,
  "perVehicle": 102.5,
  "perRoute": 102.5,
  "unused": 100,
  "perLayover": 50,
  "overvehicles": null,
  "overroutes": null,
  "route": null,
} satisfies RouteOptimizationResourceCosts

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceCosts
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)




# RouteOptimizationResourceRouteCosts

Defines the costs charged for every route the resource is assigned to, and the costs that depend on how far an individual route exceeds a threshold. The costs of each resource are evaluated separately for every route it is assigned to: when several resources are assigned to the same route, each of them charges its own costs, which are added to those of the vehicle, if the route has one, in the costs of the route.

## Properties

Name | Type
------------ | -------------
`perHour` | number
`perKilometer` | number
`perStop` | number
`overtimes` | [Array&lt;RouteOptimizationOvertimeCost&gt;](RouteOptimizationOvertimeCost.md)
`overdistances` | [Array&lt;RouteOptimizationOverdistanceCost&gt;](RouteOptimizationOverdistanceCost.md)
`overstops` | [Array&lt;RouteOptimizationOverstopCost&gt;](RouteOptimizationOverstopCost.md)
`overloads` | [Array&lt;RouteOptimizationOverloadCost&gt;](RouteOptimizationOverloadCost.md)
`repositioningEfforts` | [Array&lt;RouteOptimizationRepositioningEffortCost&gt;](RouteOptimizationRepositioningEffortCost.md)

## Example

```typescript
import type { RouteOptimizationResourceRouteCosts } from ''

// TODO: Update the object below with actual values
const example = {
  "perHour": 40,
  "perKilometer": 0.5,
  "perStop": 0.5,
  "overtimes": null,
  "overdistances": null,
  "overstops": null,
  "overloads": null,
  "repositioningEfforts": null,
} satisfies RouteOptimizationResourceRouteCosts

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceRouteCosts
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



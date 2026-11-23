
# RouteOptimizationVehicleCosts

Defines the costs for using the vehicle to execute tasks.

## Properties

Name | Type
------------ | -------------
`perHour` | number
`perKilometer` | number
`perStop` | number
`fixed` | number
`unused` | number
`overtimes` | [Array&lt;RouteOptimizationOvertimeCost&gt;](RouteOptimizationOvertimeCost.md)
`overdistances` | [Array&lt;RouteOptimizationOverdistanceCost&gt;](RouteOptimizationOverdistanceCost.md)
`overstops` | [Array&lt;RouteOptimizationOverstopCost&gt;](RouteOptimizationOverstopCost.md)
`overloads` | [Array&lt;RouteOptimizationOverloadCost&gt;](RouteOptimizationOverloadCost.md)
`repositioningEfforts` | [Array&lt;RouteOptimizationRepositioningEffortCost&gt;](RouteOptimizationRepositioningEffortCost.md)

## Example

```typescript
import type { RouteOptimizationVehicleCosts } from ''

// TODO: Update the object below with actual values
const example = {
  "perHour": 40,
  "perKilometer": 0.5,
  "perStop": 0.5,
  "fixed": 100,
  "unused": 100,
  "overtimes": null,
  "overdistances": null,
  "overstops": null,
  "overloads": null,
  "repositioningEfforts": null,
} satisfies RouteOptimizationVehicleCosts

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationVehicleCosts
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



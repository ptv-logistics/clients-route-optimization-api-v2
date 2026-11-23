
# RouteOptimizationLeg

A section of a route where a vehicle travels from one location to another.

## Properties

Name | Type
------------ | -------------
`startLocationId` | string
`departure` | Date
`endLocationId` | string
`arrival` | Date
`breaks` | [Array&lt;RouteOptimizationBreak&gt;](RouteOptimizationBreak.md)
`distance` | number
`drivingDuration` | number
`loads` | [Array&lt;RouteOptimizationLegLoad&gt;](RouteOptimizationLegLoad.md)
`compartments` | [Array&lt;RouteOptimizationCompartmentLegLoads&gt;](RouteOptimizationCompartmentLegLoads.md)
`stateOfCharge` | [RouteOptimizationLegStateOfCharge](RouteOptimizationLegStateOfCharge.md)

## Example

```typescript
import type { RouteOptimizationLeg } from ''

// TODO: Update the object below with actual values
const example = {
  "startLocationId": GHENT,
  "departure": 2023-10-03T12:00Z,
  "endLocationId": BRUSSELS,
  "arrival": 2023-10-03T13:00Z,
  "breaks": null,
  "distance": 100000,
  "drivingDuration": 2700,
  "loads": null,
  "compartments": null,
  "stateOfCharge": null,
} satisfies RouteOptimizationLeg

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationLeg
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



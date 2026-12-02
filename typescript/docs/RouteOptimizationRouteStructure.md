
# RouteOptimizationRouteStructure

A description of the route structure that can be used to reconstruct the route. Which identifier a route needs follows from the request: when `vehicles` are provided, every route must provide `vehicleId` and omit `shiftId`; when `vehicles` are omitted or empty, every route must provide `shiftId` and omit `vehicleId`.

## Properties

Name | Type
------------ | -------------
`vehicleId` | string
`shiftId` | string
`resources` | [Array&lt;RouteOptimizationAssignedResourceStructure&gt;](RouteOptimizationAssignedResourceStructure.md)
`resourceIds` | Set&lt;string&gt;
`start` | Date
`startLocationId` | string
`endLocationId` | string
`tasks` | [Array&lt;RouteOptimizationTaskStructure&gt;](RouteOptimizationTaskStructure.md)
`breaks` | [Array&lt;RouteOptimizationBreakStructure&gt;](RouteOptimizationBreakStructure.md)
`charging` | [Array&lt;RouteOptimizationChargingStructure&gt;](RouteOptimizationChargingStructure.md)
`reconstructionPolicy` | [RouteOptimizationRouteReconstructionPolicy](RouteOptimizationRouteReconstructionPolicy.md)

## Example

```typescript
import type { RouteOptimizationRouteStructure } from ''

// TODO: Update the object below with actual values
const example = {
  "vehicleId": VEHICLE-123,
  "shiftId": MONDAY-EARLY,
  "resources": null,
  "resourceIds": null,
  "start": 2023-10-03T12:00Z,
  "startLocationId": GHENT,
  "endLocationId": BRUSSELS,
  "tasks": null,
  "breaks": null,
  "charging": null,
  "reconstructionPolicy": null,
} satisfies RouteOptimizationRouteStructure

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRouteStructure
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



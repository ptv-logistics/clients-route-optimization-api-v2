
# RouteOptimizationRouteReconstructionStructure

Defines how a single route should be reconstructed. Exactly one of `routeId` and `vehicleId` must be provided. The `routeId` of a route with a vehicle is its `vehicleId`, and that of a route without a vehicle is its `shiftId`.

## Properties

Name | Type
------------ | -------------
`routeId` | string
`vehicleId` | string
`reconstructionPolicy` | [RouteOptimizationRouteReconstructionPolicy](RouteOptimizationRouteReconstructionPolicy.md)

## Example

```typescript
import type { RouteOptimizationRouteReconstructionStructure } from ''

// TODO: Update the object below with actual values
const example = {
  "routeId": ROUTE-123,
  "vehicleId": VEHICLE-123,
  "reconstructionPolicy": null,
} satisfies RouteOptimizationRouteReconstructionStructure

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRouteReconstructionStructure
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



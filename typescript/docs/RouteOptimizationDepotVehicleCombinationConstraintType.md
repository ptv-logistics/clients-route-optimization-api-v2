
# RouteOptimizationDepotVehicleCombinationConstraintType

Describes which combination of depots and vehicles have to be respected or excluded. * `DEPOT_REQUIRES_VEHICLE` - A depot from the given depot category can only be visited by a vehicle from the given vehicle category. * `VEHICLE_REQUIRES_DEPOT` - A vehicle from the given vehicle category can only visit depots from the given depot category. * `FORBIDDEN_COMBINATION` - A depot from the given depot category cannot be visited by a vehicle from the given vehicle category.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationDepotVehicleCombinationConstraintType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationDepotVehicleCombinationConstraintType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDepotVehicleCombinationConstraintType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



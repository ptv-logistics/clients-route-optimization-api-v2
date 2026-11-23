
# RouteOptimizationVehicleChargingStationCombinationConstraintType

Describes which combination of charging stations and vehicles have to be respected or excluded. * `VEHICLE_REQUIRES_CHARGING_STATION` - A vehicle from the given vehicle category can only visit charging stations from the given charging station category. * `CHARGING_STATION_REQUIRES_VEHICLE` - A charging station from the given charging station category can only be visited by a vehicle from the given vehicle category. * `FORBIDDEN_COMBINATION` - A charging station from the given charging station category cannot be visited by a vehicle from the given vehicle category.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationVehicleChargingStationCombinationConstraintType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationVehicleChargingStationCombinationConstraintType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationVehicleChargingStationCombinationConstraintType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



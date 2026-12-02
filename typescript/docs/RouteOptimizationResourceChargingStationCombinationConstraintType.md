
# RouteOptimizationResourceChargingStationCombinationConstraintType

Describes which combination of charging stations and resources have to be respected or excluded. * `CHARGING_STATION_REQUIRES_RESOURCE` - A charging station from the given charging station category can only be visited by a route whose assigned resources all match the given resource category condition. * `RESOURCE_REQUIRES_CHARGING_STATION` - A resource from the given resource category can only be assigned to routes that only visit charging stations from the given charging station category. * `FORBIDDEN_COMBINATION` - A charging station from the given charging station category cannot be visited by a route to which a resource from the given resource category is assigned. A route without resources is not restricted by these constraints.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationResourceChargingStationCombinationConstraintType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationResourceChargingStationCombinationConstraintType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceChargingStationCombinationConstraintType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



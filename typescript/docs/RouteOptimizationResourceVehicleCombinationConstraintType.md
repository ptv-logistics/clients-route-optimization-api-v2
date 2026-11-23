
# RouteOptimizationResourceVehicleCombinationConstraintType

Describes which combinations of resources and vehicles have to be respected or excluded. * `RESOURCE_REQUIRES_VEHICLE` - A resource from the given resource category can only be assigned to a vehicle from the given vehicle category. * `VEHICLE_REQUIRES_RESOURCE` - A vehicle from the given vehicle category can only be assigned resources from the given resource category. * `FORBIDDEN_COMBINATION` - A resource from the given resource category cannot be assigned to a vehicle from the given vehicle category.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationResourceVehicleCombinationConstraintType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationResourceVehicleCombinationConstraintType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceVehicleCombinationConstraintType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



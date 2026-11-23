
# RouteOptimizationOrderVehicleCombinationConstraintType

Describes which combinations of orders and vehicles have to be respected or excluded. * `ORDER_REQUIRES_VEHICLE` - An order from the given order category can only be transported by a vehicle from the given vehicle category. * `VEHICLE_REQUIRES_ORDER` - A vehicle from the given vehicle category can only transport orders from the given order category. * `FORBIDDEN_COMBINATION` - An order from the given order category cannot be transported by a vehicle from the given vehicle category.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationOrderVehicleCombinationConstraintType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationOrderVehicleCombinationConstraintType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderVehicleCombinationConstraintType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



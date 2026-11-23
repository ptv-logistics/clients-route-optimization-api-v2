
# RouteOptimizationResourceVehicleCombinationConstraint

A constraint on the combination of resources and vehicles belonging to a certain category.

## Properties

Name | Type
------------ | -------------
`type` | [RouteOptimizationResourceVehicleCombinationConstraintType](RouteOptimizationResourceVehicleCombinationConstraintType.md)
`resourceCategory` | string
`vehicleCategory` | string
`violationCost` | number

## Example

```typescript
import type { RouteOptimizationResourceVehicleCombinationConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "resourceCategory": DRIVER,
  "vehicleCategory": TRUCK,
  "violationCost": 12.5,
} satisfies RouteOptimizationResourceVehicleCombinationConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceVehicleCombinationConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



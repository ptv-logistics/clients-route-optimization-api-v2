
# RouteOptimizationOrderVehicleCombinationConstraint

A constraint on the combination of orders and vehicles belonging to a certain category.

## Properties

Name | Type
------------ | -------------
`type` | [RouteOptimizationOrderVehicleCombinationConstraintType](RouteOptimizationOrderVehicleCombinationConstraintType.md)
`orderCategory` | string
`vehicleCategory` | string
`violationCost` | number

## Example

```typescript
import type { RouteOptimizationOrderVehicleCombinationConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "orderCategory": FRESH,
  "vehicleCategory": COOLING,
  "violationCost": 12.5,
} satisfies RouteOptimizationOrderVehicleCombinationConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderVehicleCombinationConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)




# RouteOptimizationOrderCompartmentCombinationConstraint

A constraint on the combination of orders and compartments belonging to a certain category.

## Properties

Name | Type
------------ | -------------
`type` | [RouteOptimizationOrderCompartmentCombinationConstraintType](RouteOptimizationOrderCompartmentCombinationConstraintType.md)
`orderCategory` | string
`compartmentCategory` | string

## Example

```typescript
import type { RouteOptimizationOrderCompartmentCombinationConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "orderCategory": FROZEN,
  "compartmentCategory": COOLING_COMPARTMENT,
} satisfies RouteOptimizationOrderCompartmentCombinationConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderCompartmentCombinationConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



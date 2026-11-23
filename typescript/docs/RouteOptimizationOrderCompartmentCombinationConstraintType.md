
# RouteOptimizationOrderCompartmentCombinationConstraintType

Describes which combination of orders and compartments have to be respected or excluded. * `ORDER_REQUIRES_COMPARTMENT` - An order from the given order category can only be loaded into a compartment from the given compartment category. * `COMPARTMENT_REQUIRES_ORDER` - A compartment from the given compartment category can only be used to load orders from the given order category. * `FORBIDDEN_COMBINATION` - An order from the given order category cannot be loaded into a compartment from the given compartment category.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationOrderCompartmentCombinationConstraintType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationOrderCompartmentCombinationConstraintType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderCompartmentCombinationConstraintType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



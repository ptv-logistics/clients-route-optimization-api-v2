
# RouteOptimizationOrderDepotCombinationConstraintType

Describes which combinations of orders and depots have to be respected or excluded. * `ORDER_REQUIRES_DEPOT` - An order from the given order category can only be (un)loaded at a depot from the given depot category. * `DEPOT_REQUIRES_ORDER` - At a depot from the given depot category only orders from the given order category can be (un)loaded. * `FORBIDDEN_COMBINATION` - An order from the given order category cannot be (un)loaded at a depot from the given depot category.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationOrderDepotCombinationConstraintType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationOrderDepotCombinationConstraintType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderDepotCombinationConstraintType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



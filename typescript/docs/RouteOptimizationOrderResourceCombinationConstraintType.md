
# RouteOptimizationOrderResourceCombinationConstraintType

Describes which combinations of orders and resources have to be respected or excluded. * `ORDER_REQUIRES_RESOURCE` - An order from the given order category can only be scheduled on a route to which only resources from the given resource category are assigned. * `RESOURCE_REQUIRES_ORDER` - A resource from the given resource category can only be assigned to routes on which only orders from the given order category are scheduled. * `FORBIDDEN_COMBINATION` - An order from the given order category cannot be scheduled on a route to which a resource from the given resource category is assigned.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationOrderResourceCombinationConstraintType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationOrderResourceCombinationConstraintType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderResourceCombinationConstraintType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



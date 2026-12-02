
# RouteOptimizationDepotResourceCombinationConstraintType

Describes which combination of depots and resources have to be respected or excluded. * `DEPOT_REQUIRES_RESOURCE` - A depot from the given depot category can only be visited by a route to which only resources from the given resource category are assigned. * `RESOURCE_REQUIRES_DEPOT` - A resource from the given resource category can only be assigned to routes that only visit depots from the given depot category. * `FORBIDDEN_COMBINATION` - A depot from the given depot category cannot be visited by a route to which a resource from the given resource category is assigned.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationDepotResourceCombinationConstraintType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationDepotResourceCombinationConstraintType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDepotResourceCombinationConstraintType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)



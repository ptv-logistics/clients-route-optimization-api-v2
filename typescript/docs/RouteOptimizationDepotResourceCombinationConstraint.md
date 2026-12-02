
# RouteOptimizationDepotResourceCombinationConstraint

A constraint on the combination of depots and resources belonging to a certain category.

## Properties

Name | Type
------------ | -------------
`type` | [RouteOptimizationDepotResourceCombinationConstraintType](RouteOptimizationDepotResourceCombinationConstraintType.md)
`depotCategory` | string
`resourceCategory` | string

## Example

```typescript
import type { RouteOptimizationDepotResourceCombinationConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "depotCategory": NO_LOADING_BAY,
  "resourceCategory": FORK_LIFT,
} satisfies RouteOptimizationDepotResourceCombinationConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDepotResourceCombinationConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


